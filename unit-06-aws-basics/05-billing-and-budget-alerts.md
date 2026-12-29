# 5. Billing and Budget Alerts

In the cloud, resources cost money until they are deleted, even when nobody uses them. Checking costs is a normal part of DevOps work.

## What costs money?

| Resource | Counted by | Easy to forget? |
| --- | --- | --- |
| EC2 server | Running time | Yes |
| EBS disk | Size and time, **also when the server is stopped** | Yes |
| Public IPv4 address | Time, used or not | Very |
| S3 | Storage, requests, data sent to the internet | A little |
| RDS database (Unit 7) | Running time and storage | Yes |
| NAT gateway (Unit 7) | Time and data | **Very, and it is expensive** |
| Load balancer | Time and traffic | Yes |
| Data sent to the internet | Amount | A little |

IAM users, roles, security groups and key pairs are free.

## Calculate before starting

Prices differ by region and change over time, so always look them up in the [AWS Pricing Calculator](https://calculator.aws/). The method stays the same:

```text
cost = price per hour × hours
```

A month has about 730 hours. `estimate.py` uses **example prices**, which must be replaced with the real ones:

```python
HOURS = 730

# Example prices in USD. Replace them with the prices of the chosen region.
prices = {
    "server, per hour": (0.0112, HOURS),
    "public IPv4, per hour": (0.005, HOURS),
    "disk, 16 GB per month": (0.09, 16),
}

total = 0
for name, (price, amount) in prices.items():
    cost = price * amount
    total += cost
    print(f"{name:<24} {cost:6.2f}")

print(f"{'whole month':<24} {total:6.2f}")
print(f"{'one 3-hour lesson':<24} {total / HOURS * 3:6.2f}")
```

```bash
python3 estimate.py
```

```text
server, per hour           8.18
public IPv4, per hour      3.65
disk, 16 GB per month      1.44
whole month               13.27
one 3-hour lesson          0.05
```

The server costs a few cents for a lesson and about 13 USD when it is forgotten for a month. **The difference is only the clean-up.**

## Look at the current costs

In the Console, open **Billing and Cost Management**:

| Page | Shows |
| --- | --- |
| **Bills** | Costs of this month, by service and region |
| **Credits** | Remaining credits and their end date |
| **Free Tier** | Use of the free offers |
| **Cost Explorer** | Charts over time |

On a new account, billing data can take up to a day to appear. An IAM user may also see nothing at first. In that case, sign in as root once, open **Account**, and activate *IAM user and role access to Billing information*.

## Budgets

A **budget** sends an email when costs reach a limit. The *zero spend budget* from the [first note](01-what-cloud-is-using-aws.md) reports the first costs. A second budget with a monthly limit is useful too.

**In the Console:** Budgets → Create budget → Use a template → **Monthly cost budget** → amount `5` → email address.

**With the CLI:** `budget.json`:

```json
{
  "BudgetName": "monthly-5-usd",
  "BudgetLimit": { "Amount": "5", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST"
}
```

`alerts.json`, with a real email address:

```json
[
  {
    "Notification": {
      "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 50,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [{ "SubscriptionType": "EMAIL", "Address": "name@example.com" }]
  },
  {
    "Notification": {
      "NotificationType": "FORECASTED",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 100,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [{ "SubscriptionType": "EMAIL", "Address": "name@example.com" }]
  }
]
```

```bash
account="$(aws sts get-caller-identity --query Account --output text)"
aws budgets create-budget --account-id "$account" \
  --budget file://budget.json \
  --notifications-with-subscribers file://alerts.json
aws budgets describe-budgets --account-id "$account" \
  --query 'Budgets[].[BudgetName,BudgetLimit.Amount]' --output table
```

- `ACTUAL` at 50% sends an email when 2.50 USD are really spent.
- `FORECASTED` at 100% sends an email when AWS expects more than 5 USD by the end of the month. A forecast needs some weeks of data first.

### What a budget cannot do

> **⚠️ A budget is an alarm, not a brake.** It sends an email, but the servers keep running.

It is also slow. According to the [AWS documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html), budget data is updated up to three times a day, usually 8 to 12 hours after the last update. An expensive mistake can run for hours before the email arrives.

Credits need attention too. By default, budgets can count costs **after** credits are taken off, so little or nothing is reported while credits pay the bill. Check the *Credits* page regularly, and look at the advanced settings of the budget if costs before credits should be counted.

## Find forgotten resources

The best protection is a check at the end of every lesson. Save this as `~/aws-demo/aws-leftovers.sh`. It only reads and deletes nothing:

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -gt 0 ]]; then
  regions="$*"
else
  regions="$(aws ec2 describe-regions --query 'Regions[].RegionName' --output text)"
fi

found=0

show() {
  local region="$1" title="$2" result="$3"
  if [[ -n "$result" && "$result" != "None" ]]; then
    echo "[$region] $title: $(echo "$result" | tr '\n\t' '  ')"
    found=1
  fi
}

for region in $regions; do
  export AWS_REGION="$region"

  servers="$(aws ec2 describe-instances \
    --filters Name=instance-state-name,Values=pending,running,stopping,stopped \
    --query 'Reservations[].Instances[].[InstanceId,State.Name]' --output text)"
  disks="$(aws ec2 describe-volumes \
    --query 'Volumes[].[VolumeId,State]' --output text)"
  addresses="$(aws ec2 describe-addresses --query 'Addresses[].PublicIp' --output text)"
  gateways="$(aws ec2 describe-nat-gateways \
    --filter Name=state,Values=pending,available \
    --query 'NatGateways[].NatGatewayId' --output text)"
  databases="$(aws rds describe-db-instances \
    --query 'DBInstances[].DBInstanceIdentifier' --output text)"
  balancers="$(aws elbv2 describe-load-balancers \
    --query 'LoadBalancers[].LoadBalancerName' --output text)"

  show "$region" "Servers" "$servers"
  show "$region" "Disks" "$disks"
  show "$region" "Elastic IPs" "$addresses"
  show "$region" "NAT gateways" "$gateways"
  show "$region" "Databases" "$databases"
  show "$region" "Load balancers" "$balancers"
done

buckets="$(aws s3api list-buckets --query 'Buckets[].Name' --output text)"
show "all" "S3 buckets" "$buckets"

if [[ "$found" -eq 0 ]]; then
  echo "Nothing found"
fi
```

```bash
cd ~/aws-demo
bash aws-leftovers.sh ap-south-1      # one region, quick
bash aws-leftovers.sh                 # all regions, takes a few minutes
```

Example output:

```text
[ap-south-1] Servers: i-0abc123 running
[ap-south-1] Disks: vol-0def456 in-use
[all] S3 buckets: notes-backup-111122223333
```

The script checks the usual suspects, not every AWS service. The **Bills** page shows everything that really costs money, so look there too.

## Use tags

Tags are labels on resources. They answer the question *"What is this, and can it be deleted?"*

```bash
aws ec2 describe-instances --filters Name=tag:project,Values=notes \
  --query 'Reservations[].Instances[].[InstanceId,State.Name]' --output table
```

| Tag | Example |
| --- | --- |
| `Name` | `notes-server` |
| `project` | `notes` |
| `environment` | `dev` |
| `owner` | `team-a` |

## Habits that save money

1. Delete resources at the end of every lesson.
2. Run `aws-leftovers.sh` before closing the laptop.
3. Choose the smallest size that works.
4. Look at the *Bills* page once a week.
5. Create resources from code. In Unit 8, `terraform destroy` removes everything at once.

## An unexpected bill: what to do

1. Open **Bills** and find the service and the **region**.
2. Stop or delete the resource there.
3. Is it something nobody created? Then the account may be hacked: change the passwords, delete all access keys, and check for unknown IAM users.
4. Contact AWS Support and describe what happened. Billing questions are free, also without a support plan.

## Practice

1. A server was stopped a month ago. Which costs continue?
2. A budget of 5 USD exists, and a mistake costs 3 USD per hour. How much might be spent before the first email, if it takes 12 hours?
3. Change `estimate.py` to compare one server that runs all month with one that runs 3 hours a day for 20 days.
4. Run `aws-leftovers.sh` for the used region and explain every line of the result.

<details>
<summary>Answers</summary>

1. The EBS disk, and an Elastic IP if there is one. The normal public address is released when the server stops.
2. About 36 USD. The alert helps, but it does not replace the clean-up.
3. 730 hours against 60 hours. With the example price, the server alone costs about 8.18 USD against 0.67 USD.
4. Every line should belong to a known project. Anything else needs a closer look.

</details>

## Summary

- Cloud costs come from time and size, not only from use.
- A budget warns, but it is slow and stops nothing.
- Check for forgotten resources after every lesson, in every region that was used.

**Next:** [Practice project](06-practice-project.md)
