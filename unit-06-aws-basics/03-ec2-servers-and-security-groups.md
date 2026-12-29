# 3. EC2 Servers and Security Groups

**EC2** provides virtual servers, called **instances**. Everything about Linux, SSH and Docker from the earlier units is used here on a real server on the internet.

| Word | Meaning |
| --- | --- |
| **AMI** | The image a server starts from, such as Ubuntu |
| **Instance type** | The size, such as `t3.micro` (2 virtual CPUs, 1 GB memory) |
| **Key pair** | The SSH key |
| **Security group** | The firewall around the server |
| **EBS volume** | The disk |
| **User data** | A script that runs at the first start |

> **💰 Cost:** a running server, its disk and its public IPv4 address all use credits or money. Delete the server at the end of the lesson, as shown at the end of this note.

## Part 1: Start a server in the Console

1. Check the region at the top right.
2. Open **EC2 → Launch instance**.
3. **Name:** `first-server`
4. **AMI:** Ubuntu Server LTS, marked *Free tier eligible*
5. **Instance type:** `t3.micro`, marked *Free tier eligible*
6. **Key pair:** create `first-key`, type ED25519, format `.pem`. The file is downloaded only once.
7. **Network settings:** create a security group, and allow SSH from **My IP** only.
8. Click **Launch instance**.

After about a minute, copy the *Public IPv4 address* and connect:

```bash
chmod 600 ~/Downloads/first-key.pem
ssh -i ~/Downloads/first-key.pem ubuntu@<public-ip>
```

> **WSL:** copy the key into the Linux home folder first, because `chmod` may have no effect on Windows folders: `cp /mnt/c/Users/<name>/Downloads/first-key.pem ~/.ssh/`

On the server:

```bash
sudo apt update
sudo apt install -y nginx
curl -I http://localhost
exit
```

Now open `http://<public-ip>` in a browser. It loads for a long time and then fails, although Nginx is running.

## Part 2: Security groups

The security group allows only port 22, so port 80 is blocked. A *timeout* is the typical sign of this, as shown in [Unit 2](../unit-02-networking-and-scripting/04-firewalls-and-reverse-proxies.md).

Add a rule:

1. Click the instance → **Security** tab → click the security group.
2. **Edit inbound rules → Add rule**: type **HTTP**, source **Anywhere-IPv4** (`0.0.0.0/0`).
3. Save, and reload the page in the browser.

The Nginx page appears at once, without a restart.

### How security groups work

| Rule | Meaning |
| --- | --- |
| Incoming traffic | Blocked, unless a rule allows it |
| Outgoing traffic | Allowed by default |
| Replies | Always allowed; no extra rule is needed |
| Only `Allow` rules | There is no "deny" rule |

Typical rules for a web server:

| Port | Source | Reason |
| --- | --- | --- |
| 80, 443 | `0.0.0.0/0` | Visitors |
| 22 | Own address with `/32` | Administration |
| 3000, 5432 | No rule | The app and the database stay private |

> **⚠️ SSH from `0.0.0.0/0` attracts automatic attacks** within minutes. When the home address changes, edit the rule instead of opening it for everyone.

A source can also be **another security group**:

```text
web server            database server
group: web-sg         group: db-sg
                      rule: port 5432 from web-sg
```

Every server in `web-sg` can now reach the database, whatever its address is. Unit 7 uses this for RDS.

**Finish Part 1:** select `first-server` → **Instance state → Terminate instance**.

## Part 3: The same with the CLI

Clicking is good for learning, but commands can be repeated and saved. This starts a server with Docker installed and with the role from [IAM users and roles](02-iam-users-and-roles.md).

**1. Key pair**

```bash
cd ~/aws-demo
ssh-keygen -t ed25519 -f ~/.ssh/notes-key -N "" -C "notes server"
aws ec2 import-key-pair --key-name notes-key \
  --public-key-material fileb://$HOME/.ssh/notes-key.pub
```

Only the public key is sent to AWS.

**2. Security group**

```bash
my_ip="$(curl -fsS https://checkip.amazonaws.com)"

sg_id="$(aws ec2 create-security-group --group-name notes-sg \
  --description "Web and SSH for the notes server" \
  --query GroupId --output text)"

aws ec2 authorize-security-group-ingress --group-id "$sg_id" \
  --protocol tcp --port 22 --cidr "$my_ip/32"
aws ec2 authorize-security-group-ingress --group-id "$sg_id" \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

echo "$sg_id"
```

**3. A script for the first start**

`user-data.sh`:

```bash
#!/usr/bin/env bash
set -euxo pipefail

# Extra memory on disk, because t3.micro has only 1 GB
fallocate -l 1G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo "/swapfile none swap sw 0 0" >> /etc/fstab

apt-get update
apt-get install -y docker.io docker-compose-v2 unzip curl
usermod -aG docker ubuntu

curl -fsS "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscli.zip
unzip -q /tmp/awscli.zip -d /tmp
/tmp/aws/install

touch /var/log/setup-finished
```

User data runs **once**, as root, at the first start.

**4. Start the server**

```bash
ami="$(aws ssm get-parameter \
  --name /aws/service/canonical/ubuntu/server/26.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --query Parameter.Value --output text)"

instance_id="$(aws ec2 run-instances \
  --image-id "$ami" \
  --instance-type t3.micro \
  --key-name notes-key \
  --security-group-ids "$sg_id" \
  --iam-instance-profile Name=notes-server \
  --user-data file://user-data.sh \
  --metadata-options HttpTokens=required \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=16,VolumeType=gp3,Encrypted=true}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=notes-server},{Key=project,Value=notes}]' \
  --query 'Instances[0].InstanceId' --output text)"

aws ec2 wait instance-status-ok --instance-ids "$instance_id"

public_ip="$(aws ec2 describe-instances --instance-ids "$instance_id" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)"

echo "$instance_id  $public_ip"
```

| Part | Reason |
| --- | --- |
| `ssm get-parameter` | Gets the newest Ubuntu image. AMI ids differ by region and change with every update |
| `--iam-instance-profile` | Gives the server its role |
| `HttpTokens=required` | Protects the temporary access of the role against a common attack |
| `VolumeSize=16` | A 16 GB disk, with room for Docker images |
| Tags | Show later what belongs together |

The variables exist only in this terminal. In a new one, find the values again:

```bash
instance_id="$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=notes-server Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)"
```

**5. Connect and check**

Add the server to `~/.ssh/config`, so that the commands stay short:

```bash
cat >> ~/.ssh/config <<EOF

Host notes-server
    HostName $public_ip
    User ubuntu
    IdentityFile ~/.ssh/notes-key
    IdentitiesOnly yes
EOF

ssh notes-server "cloud-init status --wait; docker --version; aws sts get-caller-identity"
```

`cloud-init status --wait` waits until the user data script has finished. The last command shows that the server uses the role, without any key:

```text
"Arn": "arn:aws:sts::111122223333:assumed-role/notes-server/i-0abc123..."
```

**6. Run a container on the internet**

```bash
ssh notes-server "docker run -d --name web -p 80:80 nginx:alpine"
curl -I "http://$public_ip"
```

```text
HTTP/1.1 200 OK
```

Everyone on the internet can now open this address. Remove the container again:

```bash
ssh notes-server "docker rm -f web"
```

Keep this server if S3 and the project follow on the same day. Otherwise, go to *Clean up*.

## Stop, start, terminate

| Action | Server | Disk | Public IP | Cost |
| --- | --- | --- | --- | --- |
| **Stop** | Off | Stays | Lost | Disk only |
| **Start** | On again | Same data | A **new** one | Full |
| **Reboot** | Restarts | Stays | Stays | Full |
| **Terminate** | Deleted | Deleted by default | Lost | None |

An **Elastic IP** is an address that stays the same. AWS charges for public IPv4 addresses, whether they are used or not, so release it when it is no longer needed.

## When SSH or the website does not work

| What appears | Usual reason | Check |
| --- | --- | --- |
| SSH: `Connection timed out` | The security group does not allow this address, or the address of the laptop has changed | Compare `curl https://checkip.amazonaws.com` with the rule |
| SSH: `Permission denied (publickey)` | Wrong user or key | `ubuntu` for Ubuntu, `ec2-user` for Amazon Linux |
| SSH: `UNPROTECTED PRIVATE KEY FILE` | The key can be read by others | `chmod 600 <key>` |
| Browser: timeout | Port 80 is not open, or `https://` was typed | Inbound rules; use `http://` |
| Browser: connection refused | Nothing listens on port 80 | `docker ps`, `sudo ss -tlnp` |
| Tools are missing on the server | User data failed | `sudo tail -n 50 /var/log/cloud-init-output.log` |

If SSH worked yesterday and times out today, the home address has probably changed. Add the new one and remove the old:

```bash
sg_id="$(aws ec2 describe-security-groups --group-names notes-sg \
  --query 'SecurityGroups[0].GroupId' --output text)"
aws ec2 authorize-security-group-ingress --group-id "$sg_id" \
  --protocol tcp --port 22 --cidr "$(curl -fsS https://checkip.amazonaws.com)/32"
aws ec2 describe-security-groups --group-ids "$sg_id" \
  --query 'SecurityGroups[0].IpPermissions[?FromPort==`22`].IpRanges[].CidrIp'
aws ec2 revoke-security-group-ingress --group-id "$sg_id" \
  --protocol tcp --port 22 --cidr <old-ip>/32
```

## Clean up

```bash
aws ec2 terminate-instances --instance-ids "$instance_id"
aws ec2 wait instance-terminated --instance-ids "$instance_id"
aws ec2 delete-security-group --group-id "$sg_id"
aws ec2 delete-key-pair --key-name notes-key
```

Remove the `notes-server` block from `~/.ssh/config` as well, because the address will belong to someone else.

## Practice

1. Start a server, stop it and start it again. Compare the public address before and after.
2. Remove the rule for port 80 while a page is open in the browser, then reload. What appears?
3. An app listens on port 3000, and the security group allows 3000 from everywhere. Why is Nginx on port 80 still the better way?
4. A database server should accept connections only from the app servers. Write the CLI command for the rule. The groups are `sg-app` and `sg-db`.

<details>
<summary>Answers</summary>

1. The address changes. An Elastic IP or a DNS name solves this for real websites.
2. A timeout after some seconds. The rule takes effect right away.
3. Visitors expect port 80 and 443, HTTPS is set up in one place, and the app is not exposed directly.
4. The command:

```bash
aws ec2 authorize-security-group-ingress --group-id sg-db \
  --protocol tcp --port 5432 --source-group sg-app
```

</details>

## Summary

- An instance starts from an AMI and is protected by a security group.
- A timeout usually points to the security group.
- User data prepares a server automatically at the first start.
- Terminate what is not needed. A stopped server still pays for its disk.

**Next:** [S3 storage](04-s3-storage.md)
