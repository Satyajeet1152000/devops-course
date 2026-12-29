# 1. What Cloud Is, Using AWS

**Cloud** means renting computers, storage and databases over the internet, and paying for what is used.

| | Own server | Cloud |
| --- | --- | --- |
| Getting a server | Order it and wait for days or weeks | Ready in about a minute |
| Cost | Pay everything at the start | Pay by the hour or by use |
| More visitors | Buy another server | Add one, and remove it later |
| Broken hardware | Own problem | The provider's problem |
| Mistakes with money | Limited by what was bought | **A forgotten server costs money every hour** |

The last row is the reason why billing alerts are set up before anything else.

These notes use **AWS** (Amazon Web Services). **Microsoft Azure** and **Google Cloud** are the main alternatives. The names differ, but the ideas carry over:

| Need | AWS | Azure | Google Cloud |
| --- | --- | --- | --- |
| Virtual server | EC2 | Virtual Machines | Compute Engine |
| File storage | S3 | Blob Storage | Cloud Storage |
| Users and rights | IAM | Entra ID and RBAC | IAM |
| Managed database | RDS | Azure SQL and others | Cloud SQL |

## Regions and Availability Zones

A **region** is a place with AWS data centres, such as `ap-south-1` (Mumbai) or `us-east-1` (N. Virginia). Each region has several **Availability Zones**, which are separate groups of data centres.

```text
Region ap-south-1 (Mumbai)
├── ap-south-1a
├── ap-south-1b
└── ap-south-1c
```

Choose a region that is close to the visitors. Prices also differ between regions.

> **Most resources belong to one region.** A server that seems to have disappeared is often just in another region. Check the region name at the top right of the AWS Console first.

These notes use `ap-south-1`. Any region works, as long as it stays the same everywhere.

## Who is responsible for what?

| Part | Who |
| --- | --- |
| Buildings, hardware, network | AWS |
| Operating system on an EC2 server | The customer |
| Firewall rules, passwords, access rights | The customer |
| The app and its data | The customer |

AWS calls this the **shared responsibility model**. An open database port or a public bucket is the customer's mistake, even though it runs at AWS.

## Kinds of services

| Kind | Meaning | Example |
| --- | --- | --- |
| **IaaS** | A server; the rest is own work | EC2 |
| **PaaS** | The provider runs the system; bring the app or data | RDS, Elastic Beanstalk |
| **SaaS** | A finished program | Gmail |

More comfort usually means a higher price and less control.

## Step 1: Create an account

1. Open [aws.amazon.com](https://aws.amazon.com/) and choose to create an account. A card and a phone number are needed.
2. Choose the **free account plan**.

What the free plan offers for new accounts, according to the [AWS documentation](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html):

- 100 USD in credits, and up to 100 USD more for completing certain activities
- It ends after six months or when the credits are used up, whichever comes first
- Not every service is available

Older articles describe "12 months free" with 750 hours of a small server. That applies to accounts created before 15 July 2025. The rules can change, so read the linked page.

> **⚠️ When the free plan ends, access to the resources ends too.** Upgrade in time or save the data. After an upgrade to a paid plan, normal prices apply once the credits are gone.

## Step 2: Protect the root user

The email address used for the account is the **root user**. It can do everything, including closing the account.

1. Sign in as root.
2. Click the account name at the top right → **Security credentials**.
3. Under *Multi-factor authentication (MFA)*, assign a device, such as a passkey or an authenticator app.
4. Do **not** create access keys for root.

After this, root is used only for rare account tasks. The next note creates a user for daily work.

## Step 3: Set a budget alert now

Do this before starting any server:

1. Search for **Budgets** in the Console and click **Create budget**.
2. Choose **Use a template**, then **Zero spend budget**.
3. Enter an email address and create it.

AWS now sends an email when costs appear. [Billing and budget alerts](05-billing-and-budget-alerts.md) explains the details and the limits of this alert.

## Step 4: Install the AWS CLI

The **Console** is the website. The **CLI** does the same from the terminal, and its commands can be saved in scripts.

**Mac:**

```bash
brew install awscli
```

**Ubuntu and WSL:**

```bash
sudo apt install -y unzip curl
cd /tmp
curl -fsS "https://awscli.amazonaws.com/awscli-exe-linux-$(uname -m).zip" -o awscliv2.zip
unzip -q awscliv2.zip
sudo ./aws/install
```

```bash
aws --version
```

Version 2.32 or newer is needed for the sign-in used in the next note.

AWS also offers **CloudShell**, a terminal inside the Console with the CLI already installed and signed in. It is useful when nothing can be installed.

## Look around

After signing in as described in [IAM users and roles](02-iam-users-and-roles.md), these commands work. They only read information:

```bash
aws sts get-caller-identity                 # who am I?
aws configure get region                    # which region?
aws ec2 describe-regions --query 'Regions[].RegionName' --output text
aws ec2 describe-availability-zones --query 'AvailabilityZones[].ZoneName' --output text
```

`--query` picks parts of the answer, and `--output` can be `json`, `table` or `text`.

## ARN: the full name of a resource

Every resource in AWS has a unique name, called an **ARN**:

```text
arn:aws:s3:::my-bucket
arn:aws:iam::111122223333:user/dev-admin
arn:aws:ec2:ap-south-1:111122223333:instance/i-0abc123
        └┬┘ └───┬────┘ └────┬─────┘ └───────┬───────┘
      service  region    account id      resource
```

ARNs are used in access rules, as the next note shows. S3 and IAM leave the region empty, because their names are not tied to one region in the ARN.

## Practice

1. A shop has visitors only in India. Which region is a good choice, and why?
2. An EC2 server was attacked because its Linux was never updated. Who is responsible?
3. Match each need with an AWS service: a Linux server, storage for photos, a managed PostgreSQL, access rights.
4. A server was created yesterday and is not in the list today. What should be checked first?

<details>
<summary>Answers</summary>

1. `ap-south-1` (Mumbai) or `ap-south-2` (Hyderabad), because the distance is short and pages load faster.
2. The customer. AWS takes care of the hardware, not of the operating system on EC2.
3. EC2, S3, RDS, IAM.
4. The region at the top right of the Console.

</details>

## Checklist before continuing

- [ ] MFA is on for the root user
- [ ] No access keys exist for the root user
- [ ] A zero spend budget exists
- [ ] The AWS CLI is installed

## Summary

- Cloud means renting resources and paying for use.
- Resources belong to a region, and regions have several Availability Zones.
- AWS protects the hardware; the customer protects the servers, access and data.
- Protect the root user and set a budget first.

**Next:** [IAM users and roles](02-iam-users-and-roles.md)
