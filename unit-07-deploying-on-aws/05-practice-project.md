# 5. Practice Project: Automatic Deployment to AWS

**Goal:** a merge into `main` brings the new version of `notes-app` to AWS, without anyone logging in to a server and without a saved AWS key.

```text
merge ──► test, security, image (Unit 5) ──► deploy
                                               │ 1. proof from GitHub (OIDC) ──► temporary AWS access
                                               │ 2. image ──► ECR
                                               │ 3. command through Systems Manager
                                               ▼
visitor ──► port 80 ──► EC2: proxy ──► app ──► RDS (private)
                                        └────► CloudWatch Logs
```

## Step 1: Check what exists

This project uses everything from the earlier notes of this unit:

```bash
cd ~/aws-deploy && source save.sh && source env.sh

aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].State.Name' --output text
aws rds describe-db-instances --db-instance-identifier notes-db \
  --query 'DBInstances[0].DBInstanceStatus' --output text
aws ecr describe-repositories --repository-names notes-app \
  --query 'repositories[0].repositoryName' --output text
aws ssm get-parameters --names /notes/db-host /notes/db-password \
  --query 'Parameters[].Name' --output text
aws logs describe-log-groups --log-group-name-prefix /notes/app \
  --query 'logGroups[0].logGroupName' --output text
```

Expected: `running`, `available`, `notes-app`, both parameters, and `/notes/app`.

## Step 2: Write the server script

The script lives in the repository, next to the code. A change to the setup is then reviewed like any other change.

```bash
cd ~/notes-app
git switch main && git pull
git switch -c deploy-to-aws
mkdir -p deploy
cp ~/aws-deploy/remote.sh deploy/
```

`deploy/server.sh`:

```bash
#!/bin/sh
# Runs on the server as root. Needs IMAGE, for example:
# 111122223333.dkr.ecr.ap-south-1.amazonaws.com/notes-app:3f2a1b...
set -eu
: "${IMAGE:?IMAGE is missing}"

export HOME=/root
registry="${IMAGE%%/*}"
AWS_REGION="$(echo "$registry" | cut -d. -f4)"
export AWS_REGION

# A new server may still be installing Docker
cloud-init status --wait > /dev/null || true

mkdir -p /opt/notes
cd /opt/notes
umask 077

parameter() {
  aws ssm get-parameter --name "$1" --with-decryption --query Parameter.Value --output text
}

aws ecr get-login-password | docker login --username AWS --password-stdin "$registry" > /dev/null
docker pull -q "$IMAGE"

if [ ! -s rds-ca.pem ]; then
  curl -fsS https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem -o rds-ca.pem
fi

cat > nginx.conf <<'EOF'
server {
    listen 80;
    resolver 127.0.0.11 valid=10s;
    set $app http://app:3000;

    location / {
        proxy_pass $app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

# The containers do not run as root and must be able to read these two files
chmod 644 nginx.conf rds-ca.pem

cat > compose.yaml <<'EOF'
name: notes

services:
  proxy:
    image: nginx:alpine
    ports: ["80:80"]
    volumes: ["./nginx.conf:/etc/nginx/conf.d/default.conf:ro"]
    depends_on:
      app:
        condition: service_healthy
    restart: unless-stopped
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

  app:
    image: ${IMAGE:?}
    environment:
      PGHOST: ${DB_HOST:?}
      PGUSER: notes
      PGDATABASE: notes
      PGPASSWORD: ${DB_PASSWORD:?}
      PGSSLMODE: verify-full
      NODE_EXTRA_CA_CERTS: /rds-ca.pem
    volumes: ["./rds-ca.pem:/rds-ca.pem:ro"]
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 256m
    restart: unless-stopped
    logging:
      driver: awslogs
      options:
        awslogs-region: ${AWS_REGION:?}
        awslogs-group: /notes/app
        tag: "{{.Name}}-{{.ID}}"
EOF

db_host="$(parameter /notes/db-host)"
db_password="$(parameter /notes/db-password)"

if [ -f .env ]; then cp .env .env.old; fi
cat > .env <<EOF
IMAGE=$IMAGE
AWS_REGION=$AWS_REGION
DB_HOST=$db_host
DB_PASSWORD=$db_password
EOF

start() {
  # The value from .env must win, so remove the variable of this script
  (unset IMAGE; docker compose up -d --quiet-pull --wait --wait-timeout 120) \
    && curl -fsS --retry 5 --retry-delay 2 --retry-all-errors http://localhost/ready
}

if start; then
  echo
  echo "Running $IMAGE"
  docker image prune -af > /dev/null
  exit 0
fi

echo "The new version does not work. Its last log lines:" >&2
(unset IMAGE; docker compose logs --tail 20 app) >&2 || true

if [ -f .env.old ]; then
  echo "Going back to the version before" >&2
  mv .env.old .env
  start >&2 || true
fi
exit 1
```

| Part | Reason |
| --- | --- |
| `docker pull` comes early | When the image is missing, nothing has been touched yet |
| `umask 077` | Only root can read `.env` with the password |
| `/ready` instead of `/health` | The new version must also reach the database |
| `.env.old` | If the new version fails, the old one starts again |
| `exit 1` after going back | The pipeline must turn red, although the site works again |

Test it from the laptop with the image that is already in ECR:

```bash
bash deploy/remote.sh deploy/server.sh "IMAGE=$IMAGE"
curl "http://$PUBLIC_IP/notes"
```

The notes from the RDS note are still there, because they are in the database.

> There is a short interruption while the app container is replaced. Kubernetes solves this in Unit 10.

## Step 3: Let AWS trust GitHub

Instead of a saved key, GitHub proves who is asking. The idea is explained in [Unit 5](../unit-05-cicd-with-github-actions/03-keeping-secrets-safe.md#no-stored-cloud-keys-oidc).

**1. Register GitHub in the AWS account** (once per account):

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

**2. Create a protected environment.** In the repository, open **Settings → Environments → New environment** and name it `production`. Under *Deployment branches and tags*, choose **Selected branches and tags** and add `main`. Now only `main` can use this environment.

**3. Find the name that GitHub sends to AWS.** The proof contains a field called `sub` (subject):

```text
repo:OWNER@OWNER-ID/REPO@REPO-ID:environment:production
```

The numbers never change and are never given to someone else. Repositories created after 15 July 2026 use this format automatically. Older ones send only the names, so switch the format on. For new repositories, the command changes nothing:

```bash
cd ~/notes-app
repo="$(gh repo view --json nameWithOwner --jq .nameWithOwner)"

gh api -X PUT "repos/$repo/actions/oidc/customization/sub" \
  -F use_default=true -F use_immutable_subject=true

subject="$(gh api "repos/$repo" \
  --jq '"repo:\(.owner.login)@\(.owner.id)/\(.name)@\(.id):environment:production"')"
echo "$subject"
```

> Many older tutorials use `repo:OWNER/REPO:...` without numbers. With a new repository, that leads to `Not authorized to perform sts:AssumeRoleWithWebIdentity`.

**4. Create the role for the pipeline**

```bash
cd ~/aws-deploy
cat > github-trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::$ACCOUNT:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "$subject"
        }
      }
    }
  ]
}
EOF

cat > deploy-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LogInToEcr",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "PushTheApp",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:BatchGetImage",
        "ecr:CompleteLayerUpload",
        "ecr:DescribeImages",
        "ecr:InitiateLayerUpload",
        "ecr:PutImage",
        "ecr:UploadLayerPart"
      ],
      "Resource": "arn:aws:ecr:$REGION:$ACCOUNT:repository/notes-app"
    },
    {
      "Sid": "FindTheServer",
      "Effect": "Allow",
      "Action": ["ec2:DescribeInstances", "ssm:GetCommandInvocation"],
      "Resource": "*"
    },
    {
      "Sid": "UseTheShellDocument",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": "arn:aws:ssm:$REGION::document/AWS-RunShellScript"
    },
    {
      "Sid": "OnlyOnTheNotesServer",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": "arn:aws:ec2:$REGION:$ACCOUNT:instance/*",
      "Condition": { "StringEquals": { "ssm:resourceTag/Name": "notes-web" } }
    }
  ]
}
EOF

aws iam create-role --role-name notes-deploy \
  --assume-role-policy-document file://github-trust.json
aws iam put-role-policy --role-name notes-deploy --policy-name deploy \
  --policy-document file://deploy-policy.json
```

The pipeline may push this one image and send commands to servers named `notes-web`. It cannot delete anything or start new servers.

> **Never leave out the `sub` condition, and never write `repo:*`.** Any repository on GitHub could then use the role.

**5. Save the values in GitHub.** They are not secret, so they are *variables*:

```bash
cd ~/notes-app
gh variable set AWS_REGION --body "$REGION"
gh variable set AWS_ROLE --body "arn:aws:iam::$ACCOUNT:role/notes-deploy"
gh variable list
```

## Step 4: Change the deploy job

In `.github/workflows/ci.yml`, replace the whole `deploy` job from Unit 5:

```yaml
  deploy:
    needs: image
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    timeout-minutes: 15
    environment: production
    concurrency:
      group: production
      cancel-in-progress: false
    permissions:
      contents: read
      packages: read
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Get temporary AWS access
        uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: ${{ vars.AWS_ROLE }}
          aws-region: ${{ vars.AWS_REGION }}

      - name: Copy the tested image to ECR
        env:
          TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          source="ghcr.io/${GITHUB_REPOSITORY,,}:$GITHUB_SHA"
          account="$(aws sts get-caller-identity --query Account --output text)"
          registry="$account.dkr.ecr.$AWS_REGION.amazonaws.com"
          target="$registry/notes-app:$GITHUB_SHA"
          echo "IMAGE=$target" >> "$GITHUB_ENV"

          if aws ecr describe-images --repository-name notes-app \
               --image-ids "imageTag=$GITHUB_SHA" > /dev/null 2>&1; then
            echo "The image is already in ECR"
            exit 0
          fi

          echo "$TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
          aws ecr get-login-password | docker login --username AWS --password-stdin "$registry"
          docker pull -q "$source"
          docker tag "$source" "$target"
          docker push -q "$target"

      - name: Deploy
        run: bash deploy/remote.sh deploy/server.sh "IMAGE=$IMAGE"

      - name: Check from outside
        run: |
          address="$(aws ec2 describe-instances \
            --filters Name=tag:Name,Values=notes-web Name=instance-state-name,Values=running \
            --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)"
          curl -fsS --retry 5 --retry-delay 3 --retry-all-errors "http://$address/ready"
          echo "Deployed \`$GITHUB_SHA\` to http://$address" >> "$GITHUB_STEP_SUMMARY"
```

| Part | Reason |
| --- | --- |
| `id-token: write` | Allows the job to ask GitHub for the proof |
| `environment: production` | Appears in `sub`, and limits the job to `main` |
| `cancel-in-progress: false` | A running deployment is never cut off |
| Copy from GHCR | Exactly the image that was tested and scanned goes to AWS |
| `describe-images` first | Running the job again does not fail because of the immutable tag |

The action sets `AWS_REGION` and the temporary access for all following steps.

## Step 5: Deploy by merging

Make a visible change too. In `app.js`, below `/health`, add:

```js
  app.get("/about", (req, res) => res.json({ app: "notes-app", runsOn: "AWS" }));
```

```bash
git add .
git commit -m "Deploy to AWS"
git push -u origin deploy-to-aws
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
sleep 5
gh run watch "$(gh run list --branch main --limit 1 --json databaseId --jq '.[0].databaseId')"
curl "http://$PUBLIC_IP/about"
```

```text
{"app":"notes-app","runsOn":"AWS"}
```

From now on, a deployment is a merge.

## Step 6: Go back to an older version

**The clean way** is `git revert`, as in [Unit 5](../unit-05-cicd-with-github-actions/06-practice-project.md). It takes a few minutes, because all checks run again.

**The fast way** in an emergency uses an image that is already in ECR:

```bash
aws ecr describe-images --repository-name notes-app \
  --query 'reverse(sort_by(imageDetails,&imagePushedAt))[:5].[imageTags[0],imagePushedAt]' --output text

cd ~/notes-app
bash deploy/remote.sh deploy/server.sh "IMAGE=$REGISTRY/notes-app:<old-commit>"
```

Do the `git revert` afterwards as well. Otherwise, the next merge brings the mistake back.

## Break it and fix it

1. Change `environment: production` to `environment: test` in a branch, and merge it. Which step fails?
2. Change `PGSSLMODE` in `server.sh` to `disable`, and merge it. Is the site down afterwards?
3. Stop the server with `aws ec2 stop-instances --instance-ids "$INSTANCE_ID"`, and run the deploy job again.
4. Remove the rule for port 5432 from the group `notes-db`, then open `/ready` and `/health`.

<details>
<summary>Causes and fixes</summary>

| Case | What appears | Fix |
| --- | --- | --- |
| 1 | *Get temporary AWS access* fails with `Not authorized to perform sts:AssumeRoleWithWebIdentity`, because `sub` ends with `environment:test` | Use `production` again |
| 2 | The deployment turns red. The site is **also** down, see below | Restore the line and deploy again |
| 3 | `No running server with the name notes-web` | Start it with `aws ec2 start-instances`. It gets a new public address |
| 4 | `/ready` answers `503` or takes seconds, while `/health` is `200` | Add the rule again |

Case 2 shows a limit of the script: it goes back to the old **image**, but `compose.yaml` stays new, and the mistake is in there. Copying `compose.yaml` to `compose.yaml.old`, in the same way as `.env`, solves it. This is a good extra challenge.

</details>

## Extra challenges

1. Extend `server.sh` so that it also restores the old `compose.yaml`.
2. Require an approval for the environment `production`.
3. Create a CloudWatch alarm for `StatusCheckFailed` of the server.
4. Delete the server and create a new one with the commands from [ECR for Docker images](02-ecr-for-docker-images.md). Then deploy. Are the notes still there?

## Clean up

Unit 8 creates the same resources again with Terraform and uses the same names, so everything from this unit has to be deleted first.

> **⚠️ This deletes the database and all notes for good.**

Servers and databases first, because they use the network:

```bash
cd ~/aws-deploy && source save.sh && source env.sh

aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws rds delete-db-instance --db-instance-identifier notes-db \
  --skip-final-snapshot --delete-automated-backups
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
aws rds wait db-instance-deleted --db-instance-identifier notes-db
aws rds delete-db-subnet-group --db-subnet-group-name notes-db
```

Then the network. The order matters:

```bash
aws ec2 delete-security-group --group-id "$DB_SG"
aws ec2 delete-security-group --group-id "$WEB_SG"
for subnet in "$PUBLIC_A" "$PUBLIC_B" "$PRIVATE_A" "$PRIVATE_B"; do
  aws ec2 delete-subnet --subnet-id "$subnet"
done
aws ec2 delete-route-table --route-table-id "$PUBLIC_RT"
aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID"
aws ec2 delete-vpc --vpc-id "$VPC_ID"
```

And the rest:

```bash
aws ecr delete-repository --repository-name notes-app --force
aws ssm delete-parameters --names /notes/db-host /notes/db-password
aws logs delete-log-group --log-group-name /notes/app
aws sns delete-topic --topic-arn "$TOPIC"

aws iam remove-role-from-instance-profile --instance-profile-name notes-web --role-name notes-web
aws iam delete-instance-profile --instance-profile-name notes-web
aws iam detach-role-policy --role-name notes-web \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role-policy --role-name notes-web --policy-name app
aws iam delete-role --role-name notes-web
aws iam delete-role-policy --role-name notes-deploy --policy-name deploy
aws iam delete-role --role-name notes-deploy
aws iam delete-open-id-connect-provider --open-id-connect-provider-arn \
  "arn:aws:iam::$ACCOUNT:oidc-provider/token.actions.githubusercontent.com"

mv env.sh env.sh.old
bash ~/aws-demo/aws-leftovers.sh "$REGION"
```

Creating and deleting all this took dozens of commands in the right order. In Unit 8, it becomes `terraform apply` and `terraform destroy`.

## Checklist

- [ ] A merge into `main` changes the live app without any manual step
- [ ] GitHub has no AWS key, only a role name
- [ ] The role can be used only from `production` in this repository
- [ ] No SSH port is open
- [ ] The database has no public address
- [ ] The logs appear in CloudWatch and are deleted after 7 days
- [ ] A return to an older version was tested
- [ ] Everything was deleted at the end
