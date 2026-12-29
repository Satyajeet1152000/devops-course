# 4. CloudWatch for Logs

`docker logs` shows logs only while the container exists, and only on its own server. **CloudWatch Logs** collects them in one place, where they stay after the server is gone.

| Word | Meaning |
| --- | --- |
| **Log group** | All logs of one app, such as `/notes/app` |
| **Log stream** | Logs of one source, such as one container |
| **Retention** | How long the logs are kept |
| **Metric** | A number over time, such as CPU use |
| **Alarm** | Watches a metric and sends a message |

> **💰 Cost:** CloudWatch counts the amount of incoming logs, the storage and the data searched. A small app stays very cheap. An app that writes every detail can become expensive.

```bash
cd ~/aws-deploy && source save.sh && source env.sh
```

## Step 1: Create a log group

```bash
aws logs create-log-group --log-group-name /notes/app --tags project=notes
aws logs put-retention-policy --log-group-name /notes/app --retention-in-days 7
```

> **Without a retention, logs are kept forever** and are paid for forever. Always set it.

## Step 2: Send container logs

Docker can send logs to CloudWatch by itself. The driver is called `awslogs`. Start the app from the [RDS note](03-rds-for-databases.md) again, with four more lines:

```bash
bash remote.sh - "IMAGE=$IMAGE" "DB_HOST=$DB_HOST" "REGION=$REGION" <<'EOF'
set -eu
export AWS_REGION="$REGION"
export PGPASSWORD="$(aws ssm get-parameter --name /notes/db-password \
  --with-decryption --query Parameter.Value --output text)"

docker rm -f notes 2> /dev/null || true
docker run -d --name notes -p 80:3000 \
  --log-driver awslogs \
  --log-opt awslogs-region="$REGION" \
  --log-opt awslogs-group=/notes/app \
  --log-opt tag='{{.Name}}-{{.ID}}' \
  -v /opt/notes/rds-ca.pem:/rds-ca.pem:ro \
  -e NODE_EXTRA_CA_CERTS=/rds-ca.pem -e PGSSLMODE=verify-full \
  -e PGHOST="$DB_HOST" -e PGUSER=notes -e PGDATABASE=notes -e PGPASSWORD \
  "$IMAGE"
EOF
```

No key is needed, because the role of the server allows writing to `/notes/*`. `tag` sets the name of the log stream, so every container gets its own.

## Step 3: Read the logs

Create some traffic, including two mistakes:

```bash
curl -s "http://$PUBLIC_IP/notes" > /dev/null
curl -s -X POST "http://$PUBLIC_IP/notes" -H "Content-Type: application/json" -d '{"text":"Logged"}'
curl -s -X POST "http://$PUBLIC_IP/notes" -H "Content-Type: application/json" -d '{broken'
curl -s -X POST "http://$PUBLIC_IP/notes" -H "Content-Type: application/json" -d 'also broken'
```

Read them on the laptop:

```bash
aws logs tail /notes/app --since 10m
```

```text
2026-12-28T10:15:02 notes-3f1c2a9b7d10 notes-app on port 3000
2026-12-28T10:16:40 notes-3f1c2a9b7d10 GET /notes
2026-12-28T10:16:41 notes-3f1c2a9b7d10 POST /notes
2026-12-28T10:16:42 notes-3f1c2a9b7d10 POST /notes
2026-12-28T10:16:42 notes-3f1c2a9b7d10 Expected property name or '}' in JSON at position 1 ...
```

| Command | Shows |
| --- | --- |
| `aws logs tail /notes/app --follow` | New lines as they arrive |
| `aws logs tail /notes/app --since 1h` | The last hour |
| `aws logs tail /notes/app --since 1h --filter-pattern JSON` | Only lines that contain `JSON` |
| `aws logs tail /notes/app --since 1h --filter-pattern '?JSON ?error'` | Lines with one **or** the other word |

`docker logs notes` on the server still works too, because Docker keeps a small local copy.

## Step 4: Ask questions with Logs Insights

**Logs Insights** searches and counts. In the Console, open **CloudWatch → Logs Insights**, choose `/notes/app`, and run:

```text
fields @timestamp, @message
| filter @message like /JSON/
| sort @timestamp desc
| limit 20
```

Requests per page:

```text
parse @message /^(?<method>GET|POST) (?<path>\S+)/
| filter ispresent(method)
| stats count(*) as requests by method, path
| sort requests desc
```

Requests in groups of five minutes:

```text
filter @message like /^(GET|POST) /
| stats count(*) as requests by bin(5m)
```

The same works in the terminal:

```bash
query_id="$(aws logs start-query --log-group-name /notes/app \
  --start-time "$(($(date +%s) - 3600))" --end-time "$(date +%s)" \
  --query-string 'stats count(*) as lines by @logStream' \
  --query queryId --output text)"
sleep 5
aws logs get-query-results --query-id "$query_id" --query 'results[].[field,value]' 
```

Choose a short time range. The price depends on the amount of data that is searched.

## Step 5: Turn log lines into an alarm

Nobody reads logs all day. A **metric filter** counts certain lines, and an alarm watches the number:

```text
log lines ──► metric filter ──► metric ──► alarm ──► SNS ──► email
```

**1. Count the lines**

```bash
aws logs put-metric-filter --log-group-name /notes/app \
  --filter-name bad-json \
  --filter-pattern JSON \
  --metric-transformations \
    metricName=BadJson,metricNamespace=Notes,metricValue=1,defaultValue=0
```

**2. Prepare the email.** SNS is the AWS service that sends messages:

```bash
save TOPIC "$(aws sns create-topic --name notes-alerts --query TopicArn --output text)"
aws sns subscribe --topic-arn "$TOPIC" --protocol email --notification-endpoint name@example.com
```

Open the email from AWS and **confirm the subscription**. Without this step, no alarm ever arrives.

**3. Create the alarm**

```bash
aws cloudwatch put-metric-alarm --alarm-name notes-bad-json \
  --namespace Notes --metric-name BadJson \
  --statistic Sum --period 60 --evaluation-periods 1 \
  --threshold 5 --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$TOPIC"
```

**4. Test it**

```bash
for i in {1..10}; do
  curl -s -o /dev/null -X POST "http://$PUBLIC_IP/notes" \
    -H "Content-Type: application/json" -d '{broken'
done
sleep 120
aws cloudwatch describe-alarms --alarm-names notes-bad-json \
  --query 'MetricAlarms[0].[StateValue,StateReason]' --output text
```

```text
ALARM   Threshold Crossed: 1 datapoint [10.0 ...] was greater than or equal to the threshold (5.0).
```

An email arrives too. The filter counts only lines that arrive after it was created.

## Metrics that exist already

EC2 and RDS send metrics without any setup:

```bash
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value="$INSTANCE_ID" \
  --start-time "$(date -u -r $(($(date +%s) - 3600)) +%FT%TZ 2> /dev/null || date -u -d '1 hour ago' +%FT%TZ)" \
  --end-time "$(date -u +%FT%TZ)" \
  --period 300 --statistics Average \
  --query 'sort_by(Datapoints,&Timestamp)[].[Timestamp,Average]' --output table
```

(The long `--start-time` works with the different `date` commands of macOS and Linux.)

| Metric | Service | Why it matters |
| --- | --- | --- |
| `CPUUtilization` | EC2, RDS | Too much work |
| `StatusCheckFailed` | EC2 | The server has a problem |
| `FreeStorageSpace` | RDS | A full disk stops the database |
| `DatabaseConnections` | RDS | Too many open connections |

Memory and disk use of an EC2 server are **not** included. AWS sees the server only from outside, so these need the CloudWatch agent inside. Unit 11 uses Prometheus and Grafana for this kind of monitoring.

## What belongs in logs?

| Good | Bad |
| --- | --- |
| What happened, and when | Passwords, tokens, keys |
| Errors with their reason | Personal data |
| An id that connects lines of one request | Every step of every loop |

Logs as JSON are easier to search, because CloudWatch finds the fields by itself:

```js
console.log(JSON.stringify({ level: "info", method: "GET", path: "/notes", ms: 12 }));
```

```text
filter ms > 500 | stats count(*) by path
```

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| The container does not start: `ResourceNotFoundException` | The log group does not exist | Create it first |
| `AccessDeniedException` for `logs:CreateLogStream` | The role lacks the right, or the group name does not match `/notes/*` | Check the policy |
| `NoCredentialProviders` or a similar message | The server has no role | Attach the instance profile |
| No email | The subscription was not confirmed | Look in the spam folder |
| The alarm stays `INSUFFICIENT_DATA` | No values yet | Wait a few minutes, check namespace and metric name |

## Practice

1. Show only `POST` lines of the last 30 minutes.
2. Write a Logs Insights query that counts all lines per hour.
3. Which metric and which threshold would warn before the disk of the RDS database is full? The disk has 20 GB.
4. The app prints the full request, including a password. What has to happen now?

<details>
<summary>Answers</summary>

1. `aws logs tail /notes/app --since 30m --filter-pattern POST`
2. `stats count(*) as lines by bin(1h)`
3. `FreeStorageSpace` of `AWS/RDS` below about 4 GB. The metric uses bytes, so the threshold is `4000000000`.
4. Remove the output from the code, change the password, and delete the log streams that contain it. Everyone who can read the logs could have seen it.

</details>

## Clean up

Remove the test container, because the project starts the app in another way. The log group stays:

```bash
echo 'docker rm -f notes' | bash remote.sh -
aws cloudwatch delete-alarms --alarm-names notes-bad-json
aws logs delete-metric-filter --log-group-name /notes/app --filter-name bad-json
```

## Summary

- CloudWatch keeps logs after containers and servers are gone.
- Always set a retention.
- Logs Insights answers questions; metric filters and alarms send a message.
- Never write secrets into logs.

**Next:** [Practice project](05-practice-project.md)
