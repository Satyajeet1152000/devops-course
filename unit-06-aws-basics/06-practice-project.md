# 6. Practice Project: a Live App on a Public URL

**Goal:** `notes-app` runs on an AWS server, everyone can open it, and the database is saved to S3 every night.

```text
                         ┌───────────── EC2 (t3.micro) ─────────────┐
visitor ──► port 80 ──►  │ proxy ──► app ──► db ──► volume          │
  security group         │                    │                     │
                         │               backup.sh ── role ──┐      │
                         └────────────────────────────────────┼─────┘
GitHub registry ── image from Unit 5 ──► EC2                  ▼
                                                    S3 bucket (private)
```

> **💰 Cost:** this uses a server, a disk, a public address and a little S3 storage. Do the last step, *Clean up*, on the same day, unless the app should stay online.

## Step 1: Check what is needed

- The image from [Unit 5](../unit-05-cicd-with-github-actions/06-practice-project.md), published and **public** on `ghcr.io`
- The role `notes-server` from [IAM users and roles](02-iam-users-and-roles.md)
- The server `notes-server` from [EC2 servers and security groups](03-ec2-servers-and-security-groups.md), Part 3
- The bucket `notes-backup-<account>` from [S3 storage](04-s3-storage.md)
- A budget alert

```bash
aws sts get-caller-identity
account="$(aws sts get-caller-identity --query Account --output text)"
bucket="notes-backup-$account"

aws s3 ls "s3://$bucket" > /dev/null && echo "bucket: ok"
aws iam get-role --role-name notes-server --query Role.RoleName --output text
ssh notes-server "docker compose version && aws sts get-caller-identity"
```

If the server was deleted, repeat Part 3 of the EC2 note. It takes about five minutes.

## Step 2: Prepare the files

```bash
mkdir -p ~/notes-deploy && cd ~/notes-deploy
cp ~/notes-app/nginx.conf .
```

The server needs only three files. The source code stays in Git, because the image already contains the app.

`compose.yaml`:

```yaml
name: notes

services:
  proxy:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [front]
    depends_on:
      app:
        condition: service_healthy
    restart: unless-stopped
    logging: &logging
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

  app:
    image: ${APP_IMAGE:?Set APP_IMAGE in .env}
    environment:
      PGHOST: db
      PGUSER: notes
      PGPASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      PGDATABASE: notes
    networks: [front, back]
    depends_on:
      db:
        condition: service_healthy
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 256m
    restart: unless-stopped
    logging: *logging

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_USER: notes
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      POSTGRES_DB: notes
    volumes:
      - db-data:/var/lib/postgresql
    networks: [back]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U notes -d notes"]
      interval: 5s
      timeout: 3s
      retries: 20
    restart: unless-stopped
    logging: *logging

networks:
  front:
  back:
    internal: true

volumes:
  db-data:
```

Compared with Unit 4, the app uses a finished image instead of `build`, the proxy uses port 80, and the logs have a size limit. `&logging` and `*logging` are YAML's way to write something once and use it again.

`backup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"

bucket="${1:?Usage: backup.sh <bucket>}"
file="$(mktemp)"
trap 'rm -f "$file"' EXIT

docker compose exec -T db pg_dump -U notes notes | gzip > "$file"

key="backups/notes-$(date +%Y%m%d-%H%M%S).sql.gz"
aws s3 cp "$file" "s3://$bucket/$key" --only-show-errors
echo "$(date '+%F %T') saved s3://$bucket/$key"
```

`trap` removes the temporary file at the end, also after an error.

## Step 3: Write the deployment script

`deploy.sh` runs on the laptop:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"

image="${1:?Usage: deploy.sh <image>}"
server="${SERVER:-notes-server}"

echo "Copying files"
ssh "$server" "mkdir -p ~/notes"
scp -q compose.yaml nginx.conf backup.sh "$server:~/notes/"

echo "Starting $image"
ssh "$server" "bash -s -- '$image'" <<'EOF'
set -euo pipefail
cd ~/notes
image="$1"

# Create the password once, on the server, and keep it
if [[ ! -f .env ]]; then
  (umask 077; echo "DB_PASSWORD=$(openssl rand -hex 16)" > .env)
fi

grep -v '^APP_IMAGE=' .env > .env.new || true
echo "APP_IMAGE=$image" >> .env.new
chmod 600 .env.new

docker pull -q "$image"
mv .env.new .env
docker compose up -d --wait --wait-timeout 120
docker compose ps
EOF

address="$(ssh -G "$server" | awk '$1 == "hostname" {print $2}')"
curl -fsS --retry 5 --retry-delay 2 "http://$address/ready"
echo
echo "Live: http://$address/notes"
```

| Part | Reason |
| --- | --- |
| The password is created on the server | It never leaves the server and is not on the laptop or in Git |
| `docker pull` comes before `mv` | A wrong image name does not touch the running app |
| `--wait` | The script continues only when everything is healthy |
| The last `curl` runs on the laptop | It tests the way a visitor takes, including the security group |

## Step 4: Deploy

Use the image of the newest commit:

```bash
image="ghcr.io/<username>/notes-app:$(git -C ~/notes-app rev-parse origin/main)"
bash deploy.sh "$image"
```

The end of the output should be:

```text
{"status":"ready"}
Live: http://<public-ip>/notes
```

Save a note and open the address on a phone, without the home Wi-Fi:

```bash
address="$(ssh -G notes-server | awk '$1 == "hostname" {print $2}')"
curl -X POST "http://$address/notes" \
  -H "Content-Type: application/json" -d '{"text":"Hello from AWS"}'
curl "http://$address/notes"
```

> This demo has no login and no HTTPS. Everyone who knows the address can read and add notes, so save nothing private in it. HTTPS needs a domain name; the way to do it is described in [Unit 2](../unit-02-networking-and-scripting/04-firewalls-and-reverse-proxies.md).

## Step 5: Back up to S3

```bash
ssh notes-server "bash ~/notes/backup.sh $bucket"
aws s3 ls "s3://$bucket/backups/"
```

Run it every night at 02:00 UTC:

```bash
ssh notes-server "(crontab -l 2>/dev/null | grep -v backup.sh; \
  echo '0 2 * * * PATH=/usr/local/bin:/usr/bin:/bin bash \$HOME/notes/backup.sh $bucket >> \$HOME/notes/backup.log 2>&1') | crontab -"
ssh notes-server "crontab -l"
```

`PATH` is set because cron knows only a few folders, and the AWS CLI is in `/usr/local/bin`. If `crontab` is missing on the server, run `sudo apt install -y cron` there first.

**Test the restore** into a second database:

```bash
key="$(aws s3 ls "s3://$bucket/backups/notes-" | sort | tail -n 1 | awk '{print $4}')"

ssh notes-server "cd ~/notes && set -o pipefail \
  && docker compose exec -T db createdb -U notes restore_test \
  && aws s3 cp s3://$bucket/backups/$key - | gunzip \
     | docker compose exec -T db psql -q -U notes -d restore_test \
  && docker compose exec -T db psql -U notes -d restore_test -c 'SELECT * FROM notes;'; \
  docker compose exec -T db dropdb -U notes restore_test"
```

The note `Hello from AWS` should appear.

## Step 6: Check from outside

```bash
for port in 22 80 3000 5432; do
  nc -zv -w 3 "$address" "$port" 2>&1 | tail -n 1
done
```

Only ports 22 and 80 should answer, and port 22 only from the allowed address.

Add the site to `sites.json` from [Unit 2](../unit-02-networking-and-scripting/07-practice-project.md), using `/ready` and the text `ready`. The health check now watches a real server from another machine.

**Test a reboot:**

```bash
ssh notes-server "sudo reboot" || true
sleep 60
curl -fsS --retry 10 --retry-delay 5 --retry-all-errors "http://$address/ready"
```

The app returns by itself, because of `restart: unless-stopped`.

## Step 7: Update and go back

Make a small change in `notes-app`, open a pull request, and merge it when the pipeline is green. Then deploy the new image:

```bash
git -C ~/notes-app fetch
bash deploy.sh "ghcr.io/<username>/notes-app:$(git -C ~/notes-app rev-parse origin/main)"
```

Go back by deploying the older commit with the same script:

```bash
bash deploy.sh "ghcr.io/<username>/notes-app:$(git -C ~/notes-app rev-parse origin/main~1)"
```

This still needs a person who runs the script. Unit 7 lets the pipeline do it.

## Break it and fix it

1. In the Console, remove the rule for port 80, then open the page.
2. On the server, run `cd ~/notes && docker compose stop app`, then open the page.
3. Run `bash deploy.sh ghcr.io/<username>/notes-app:wrong`. Does the running app still work?
4. In IAM, delete the policy `backup-bucket` from the role, and run the backup again after a minute.

<details>
<summary>Causes and fixes</summary>

| Case | What appears | Fix |
| --- | --- | --- |
| 1 | Timeout | Add the rule for port 80 again |
| 2 | `502 Bad Gateway` from the proxy | `docker compose start app` |
| 3 | The script stops at `docker pull`, and the old version keeps running | Use an image that exists |
| 4 | `AccessDenied` for `s3:PutObject` | Create the policy again with `put-role-policy` |

</details>

## Clean up

Save the notes first if they are still needed:

```bash
ssh notes-server "bash ~/notes/backup.sh $bucket"
```

Delete the server and what belongs to it:

```bash
instance_id="$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=notes-server Name=instance-state-name,Values=running,stopped \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)"
echo "$instance_id"

aws ec2 terminate-instances --instance-ids "$instance_id"
aws ec2 wait instance-terminated --instance-ids "$instance_id"
aws ec2 delete-security-group --group-name notes-sg
aws ec2 delete-key-pair --key-name notes-key
```

The role and the bucket cost little or nothing and are useful in Unit 7. To delete them as well:

```bash
aws iam remove-role-from-instance-profile \
  --instance-profile-name notes-server --role-name notes-server
aws iam delete-instance-profile --instance-profile-name notes-server
aws iam delete-role-policy --role-name notes-server --policy-name backup-bucket
aws iam delete-role --role-name notes-server
```

For the bucket, use **Empty** and then **Delete** in the Console.

Finally, check that nothing was forgotten, using the script from [Billing and budget alerts](05-billing-and-budget-alerts.md):

```bash
bash ~/aws-demo/aws-leftovers.sh ap-south-1
```

## Checklist

- [ ] The app opens on a phone through its public address
- [ ] Only ports 22 and 80 are open, and 22 only for one address
- [ ] No AWS key is saved on the server
- [ ] A backup is in S3 and was restored once
- [ ] The app returns after a reboot
- [ ] An update and a return to the old version both worked
- [ ] Everything was deleted at the end, and `aws-leftovers.sh` shows nothing unexpected

## What is still missing for a real product?

| Missing | Solution in later units |
| --- | --- |
| Deployment by hand | Pipeline with OIDC (Unit 7) |
| The database is on the same server as the app | RDS (Unit 7) |
| Resources are created with many commands | Terraform (Unit 8) |
| A short interruption during updates | Kubernetes (Unit 10) |
| Nobody is told when it breaks | Monitoring and alerts (Unit 11) |
