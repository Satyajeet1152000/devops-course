# 3. RDS for Databases

**RDS** (Relational Database Service) runs databases such as PostgreSQL and MySQL. AWS takes care of the server below.

| Task | PostgreSQL in a container | RDS |
| --- | --- | --- |
| Install and update the system | Own work | AWS |
| Backups | Own script | Automatic, every day |
| Go back to a certain minute | Hard | Built in |
| Second copy in another zone | Hard | One setting (Multi-AZ) |
| Price | Only the server | Higher |
| Choose tables, queries and rights | Own work | Own work |

A container is fine for development and tests. For data that matters, a managed database saves a lot of work.

> **💰 Cost:** an RDS database costs money every hour, plus its storage. The free account plan allows `db.t3.micro` and `db.t4g.micro`, according to the [RDS free tier page](https://aws.amazon.com/rds/free/).

```bash
cd ~/aws-deploy && source save.sh && source env.sh
```

## Step 1: Keep the password in Parameter Store

The password must be known to the app, but it should not be in Git or on a laptop. **Parameter Store** keeps small values and can encrypt them:

```bash
aws ssm put-parameter --name /notes/db-password --type SecureString \
  --value "$(openssl rand -hex 24)" --query Tier --output text
```

```text
Standard
```

The password was never shown. Standard parameters are free.

> **Secrets Manager** is the bigger alternative. It can also change passwords automatically, and it costs money per secret.

## Step 2: Create the database

RDS needs to know which subnets it may use:

```bash
aws rds create-db-subnet-group --db-subnet-group-name notes-db \
  --db-subnet-group-description "Private subnets of notes-app" \
  --subnet-ids "$PRIVATE_A" "$PRIVATE_B"
```

```bash
aws rds create-db-instance \
  --db-instance-identifier notes-db \
  --engine postgres --engine-version 18 \
  --db-instance-class db.t4g.micro \
  --allocated-storage 20 --storage-type gp3 --storage-encrypted \
  --db-name notes \
  --master-username notes \
  --master-user-password "$(aws ssm get-parameter --name /notes/db-password \
      --with-decryption --query Parameter.Value --output text)" \
  --db-subnet-group-name notes-db \
  --vpc-security-group-ids "$DB_SG" \
  --no-publicly-accessible \
  --no-multi-az \
  --backup-retention-period 1 \
  --tags Key=project,Value=notes \
  --query 'DBInstance.DBInstanceStatus' --output text
```

| Option | Meaning |
| --- | --- |
| `--db-instance-class` | The size. The processor type (`t4g` is ARM) does not matter to the app, because only the network is used |
| `--no-publicly-accessible` | No public address. **Always check this one** |
| `--storage-encrypted` | The disk is encrypted. This cannot simply be switched on later |
| `--no-multi-az` | One copy only. A real product would use two |
| `--backup-retention-period` | Automatic backups are kept for this many days |

Creating it takes about 5 to 15 minutes:

```bash
aws rds wait db-instance-available --db-instance-identifier notes-db

save DB_HOST "$(aws rds describe-db-instances --db-instance-identifier notes-db \
  --query 'DBInstances[0].Endpoint.Address' --output text)"
aws ssm put-parameter --name /notes/db-host --type String --value "$DB_HOST"
```

```text
DB_HOST=notes-db.abc123xyz.ap-south-1.rds.amazonaws.com
```

Always use this name. The IP address behind it can change.

## Step 3: Check who can reach it

From the laptop:

```bash
nc -zv -w 5 "$DB_HOST" 5432
```

This fails, as planned. From the server it works:

```bash
bash remote.sh - "DB_HOST=$DB_HOST" <<'EOF'
timeout 5 bash -c "</dev/tcp/$DB_HOST/5432" && echo "port 5432: open"
EOF
```

## Step 4: Connect with encryption

RDS for PostgreSQL 15 and newer accepts only encrypted connections. A good client also checks that it talks to the real server. For this it needs the certificates of AWS, which are public:

```bash
bash remote.sh - "DB_HOST=$DB_HOST" "REGION=$REGION" <<'EOF'
set -eu
mkdir -p /opt/notes
curl -fsS https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem \
  -o /opt/notes/rds-ca.pem

export AWS_REGION="$REGION"
export PGPASSWORD="$(aws ssm get-parameter --name /notes/db-password \
  --with-decryption --query Parameter.Value --output text)"

docker run --rm -e PGPASSWORD -v /opt/notes/rds-ca.pem:/rds-ca.pem:ro postgres:18-alpine \
  psql "host=$DB_HOST user=notes dbname=notes sslmode=verify-full sslrootcert=/rds-ca.pem" \
  -c "SELECT version();" \
  -c "SELECT ssl, version FROM pg_stat_ssl WHERE pid = pg_backend_pid();"
EOF
```

```text
 PostgreSQL 18.7 on aarch64-unknown-linux-gnu, ...
 ssl | version
-----+---------
 t   | TLSv1.3
```

`-e PGPASSWORD` without a value passes the variable on, so the password does not appear in the command.

| `sslmode` | Encrypted | Checks the server |
| --- | --- | --- |
| `disable` | No | No |
| `require` | Yes | No |
| `verify-full` | Yes | **Yes** |

## Step 5: Connect the app

The code of `notes-app` does not change. The package `pg` reads all settings from the environment:

```bash
bash remote.sh - "IMAGE=$IMAGE" "DB_HOST=$DB_HOST" "REGION=$REGION" <<'EOF'
set -eu
export AWS_REGION="$REGION"
export PGPASSWORD="$(aws ssm get-parameter --name /notes/db-password \
  --with-decryption --query Parameter.Value --output text)"

docker rm -f notes 2> /dev/null || true
docker run -d --name notes -p 80:3000 \
  -v /opt/notes/rds-ca.pem:/rds-ca.pem:ro \
  -e NODE_EXTRA_CA_CERTS=/rds-ca.pem \
  -e PGSSLMODE=verify-full \
  -e PGHOST="$DB_HOST" -e PGUSER=notes -e PGDATABASE=notes -e PGPASSWORD \
  "$IMAGE"
sleep 5
docker logs notes
curl -fsS http://localhost/ready
EOF
```

```text
notes-app on port 3000
{"status":"ready"}
Status: Success
```

`NODE_EXTRA_CA_CERTS` tells Node.js to trust the AWS certificates too.

Test it from outside:

```bash
save PUBLIC_IP "$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)"

curl -X POST "http://$PUBLIC_IP/notes" \
  -H "Content-Type: application/json" -d '{"text":"Saved in RDS"}'
curl "http://$PUBLIC_IP/notes"
```

The server holds no data any more. It can be deleted and replaced without losing a note.

## Backups and restore

RDS makes a backup every day and also saves the changes in between. For an important change, make an extra **snapshot** by hand:

```bash
aws rds create-db-snapshot --db-instance-identifier notes-db \
  --db-snapshot-identifier notes-before-change
aws rds wait db-snapshot-available --db-snapshot-identifier notes-before-change
```

A restore never overwrites the existing database. It always creates a **new** one:

```bash
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier notes-db-restored \
  --db-snapshot-identifier notes-before-change \
  --db-instance-class db.t4g.micro \
  --db-subnet-group-name notes-db \
  --vpc-security-group-ids "$DB_SG" \
  --no-publicly-accessible
aws rds wait db-instance-available --db-instance-identifier notes-db-restored
```

After checking the data, point the app to the new address. `restore-db-instance-to-point-in-time` does the same for a chosen minute.

> **💰** The restored copy is a second database with its own price. Delete it after the test:

```bash
aws rds delete-db-instance --db-instance-identifier notes-db-restored \
  --skip-final-snapshot --delete-automated-backups
aws rds delete-db-snapshot --db-snapshot-identifier notes-before-change
```

> **⚠️** Automatic backups disappear together with the database, unless they are kept on purpose. `--skip-final-snapshot` deletes the data for good. Use it only for practice databases.

## Stop the database for a break

```bash
aws rds stop-db-instance --db-instance-identifier notes-db
aws rds start-db-instance --db-instance-identifier notes-db
```

A stopped database still pays for its storage, and AWS **starts it again automatically after seven days**. For a longer break, delete it.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| Timeout | Security group or subnet | Is the server in `notes-web`? Does `notes-db` allow this group? |
| `no pg_hba.conf entry for host ... no encryption` | The connection is not encrypted | Set `PGSSLMODE=verify-full` |
| `self-signed certificate in certificate chain` | The AWS certificates are missing | Check `NODE_EXTRA_CA_CERTS` and the mounted file |
| `password authentication failed` | Wrong password or user | Compare with `/notes/db-password` |
| `DBSubnetGroupDoesNotCoverEnoughAZs` | All subnets are in one zone | Use two zones |

Do not "fix" a certificate error with `PGSSLMODE=no-verify`. The connection would work, but the app could be talking to a fake server.

## Practice

1. Why is the database class ARM (`t4g`), while the app server is `amd64`, and why does it still work?
2. A note was deleted by mistake at 14:32. Which kind of restore helps?
3. Show all tables of the database from the server.
4. The app uses the administrator account of the database. What would be better?

<details>
<summary>Answers</summary>

1. The app talks to the database over the network with the PostgreSQL protocol. The processor type is not visible.
2. A point-in-time restore to 14:31. It creates a new database, and the missing note can be copied from there.
3. Use the command from step 4 with `-c "\dt"`.
4. A separate database user that may only read and write the tables of the app. The administrator is then used only for changes to the database itself.

</details>

## Summary

- RDS takes over installation, updates and backups.
- The database has no public address, and only the app's security group may connect.
- The password is in Parameter Store, and the server reads it through its role.
- Encrypt the connection and check the certificate.
- A restore always creates a new database.

**Next:** [CloudWatch for logs](04-cloudwatch-for-logs.md)
