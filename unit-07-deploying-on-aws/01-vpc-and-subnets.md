# 1. VPC and Subnets

In Unit 6, the app and its database ran on one server. In this unit, each part gets a proper place on AWS:

```text
                    VPC 10.0.0.0/16
              ┌──────────────────────────────────────────┐
visitor ────► │ public subnets        private subnets    │
   internet   │ EC2 with the app ───► RDS database       │
   gateway    │ 10.0.1.0/24           10.0.11.0/24       │
              │ 10.0.2.0/24           10.0.12.0/24       │
              └──────────────────────────────────────────┘
```

| Note | What is added |
| --- | --- |
| 1. VPC and subnets | The network |
| 2. ECR | A place for the images, and the server |
| 3. RDS | The database |
| 4. CloudWatch | Logs and alarms |
| 5. Practice project | A pipeline that deploys to all of this |

> **💰 Cost:** the network in this note is free. The server, its public address and the database in the next notes are not. The [clean-up](05-practice-project.md#clean-up) is at the end of the project. If the unit takes several days, stop or delete the server and the database in between.

## What is a VPC?

A **VPC** (Virtual Private Cloud) is a private network inside AWS. Every account has a **default VPC** in each region, and Unit 6 used it. Its subnets are all public, so a separate VPC is better for real projects.

| Part | Job |
| --- | --- |
| **Subnet** | A range of addresses in **one** Availability Zone |
| **Internet gateway** | Connects the VPC to the internet |
| **Route table** | Decides where traffic goes |
| **Security group** | Decides which traffic a server accepts |

## What makes a subnet public?

Only its route table. There is no "public" switch.

```text
public subnet                       private subnet
10.0.0.0/16  → local                10.0.0.0/16  → local
0.0.0.0/0    → internet gateway     (nothing else)
```

- `local` means that all subnets inside the VPC can reach each other.
- `0.0.0.0/0` means every other address.

A server also needs a public IP address to be reachable. A database needs neither, so it belongs in a private subnet.

## Prepare a folder

The resources get ids such as `vpc-0abc123`. The ids are needed in all notes of this unit, so they are saved in a file:

```bash
mkdir -p ~/aws-deploy && cd ~/aws-deploy
aws sts get-caller-identity --query Arn --output text
aws configure get region
```

`save.sh`:

```bash
# Usage: save NAME value
save() {
  if [[ -z "$2" || "$2" == "None" ]]; then
    echo "$1 is empty, so it was not saved" >&2
    return 1
  fi
  export "$1=$2"
  echo "export $1=$2" >> ~/aws-deploy/env.sh
  echo "$1=$2"
}
```

```bash
source save.sh
save REGION "$(aws configure get region)"
save ACCOUNT "$(aws sts get-caller-identity --query Account --output text)"
```

**In every new terminal,** run this first:

```bash
cd ~/aws-deploy && source save.sh && source env.sh
```

## Step 1: Create the VPC

```bash
save VPC_ID "$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=notes-vpc},{Key=project,Value=notes}]' \
  --query Vpc.VpcId --output text)"

aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames
```

The addresses come from the plan in [Unit 2](../unit-02-networking-and-scripting/02-tcp-ip-model-and-basic-subnetting.md). A range cannot be changed easily later, and it should not overlap with other networks that may be connected one day.

## Step 2: Create four subnets

Two Availability Zones are used. If one has a problem, the other still works. RDS also requires subnets in at least two zones.

```bash
save ZONE_A "$(aws ec2 describe-availability-zones --query 'AvailabilityZones[0].ZoneName' --output text)"
save ZONE_B "$(aws ec2 describe-availability-zones --query 'AvailabilityZones[1].ZoneName' --output text)"

create_subnet() {
  aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block "$2" --availability-zone "$3" \
    --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$1},{Key=project,Value=notes}]" \
    --query Subnet.SubnetId --output text
}

save PUBLIC_A  "$(create_subnet notes-public-a  10.0.1.0/24  "$ZONE_A")"
save PUBLIC_B  "$(create_subnet notes-public-b  10.0.2.0/24  "$ZONE_B")"
save PRIVATE_A "$(create_subnet notes-private-a 10.0.11.0/24 "$ZONE_A")"
save PRIVATE_B "$(create_subnet notes-private-b 10.0.12.0/24 "$ZONE_B")"
```

AWS keeps five addresses of every subnet for itself, so a `/24` has 251 usable addresses instead of 254.

Servers in the public subnets should get a public address automatically:

```bash
aws ec2 modify-subnet-attribute --subnet-id "$PUBLIC_A" --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id "$PUBLIC_B" --map-public-ip-on-launch
```

## Step 3: Connect the public subnets to the internet

At this point all four subnets are private. Create an internet gateway and a route:

```bash
save IGW_ID "$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=notes-igw},{Key=project,Value=notes}]' \
  --query InternetGateway.InternetGatewayId --output text)"
aws ec2 attach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"

save PUBLIC_RT "$(aws ec2 create-route-table --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=notes-public},{Key=project,Value=notes}]' \
  --query RouteTable.RouteTableId --output text)"
aws ec2 create-route --route-table-id "$PUBLIC_RT" \
  --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID"

aws ec2 associate-route-table --route-table-id "$PUBLIC_RT" --subnet-id "$PUBLIC_A"
aws ec2 associate-route-table --route-table-id "$PUBLIC_RT" --subnet-id "$PUBLIC_B"
```

The private subnets use the **main route table** of the VPC, which contains only the `local` route.

## Step 4: Create the security groups

```bash
save WEB_SG "$(aws ec2 create-security-group --group-name notes-web \
  --description "Web server of notes-app" --vpc-id "$VPC_ID" --query GroupId --output text)"
save DB_SG "$(aws ec2 create-security-group --group-name notes-db \
  --description "Database of notes-app" --vpc-id "$VPC_ID" --query GroupId --output text)"

aws ec2 authorize-security-group-ingress --group-id "$WEB_SG" \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id "$DB_SG" \
  --protocol tcp --port 5432 --source-group "$WEB_SG"
```

| Group | Allows | From |
| --- | --- | --- |
| `notes-web` | Port 80 | Everyone |
| `notes-db` | Port 5432 | Only servers in `notes-web` |

There is **no rule for SSH**. From this unit on, commands reach the server through AWS Systems Manager, so port 22 stays closed. The [next note](02-ecr-for-docker-images.md) shows how.

The database now has two protections: no route from the internet, and a security group that accepts only the web server.

## Check the result

```bash
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'sort_by(Subnets,&CidrBlock)[].[Tags[?Key==`Name`]|[0].Value,CidrBlock,AvailabilityZone,MapPublicIpOnLaunch]' \
  --output table
```

```text
|  notes-public-a   |  10.0.1.0/24   |  ap-south-1a  |  True   |
|  notes-private-a  |  10.0.11.0/24  |  ap-south-1a  |  False  |
|  notes-private-b  |  10.0.12.0/24  |  ap-south-1b  |  False  |
|  notes-public-b   |  10.0.2.0/24   |  ap-south-1b  |  True   |
```

```bash
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'RouteTables[].Routes[].[RouteTableId,DestinationCidrBlock,GatewayId]' --output table
```

One table has the route `0.0.0.0/0` to `igw-...`, and the other has only `local`.

In the Console, open **VPC → Your VPCs → notes-vpc → Resource map**. It draws the subnets, route tables and gateway as a picture.

## How do private servers reach the internet?

A server in a private subnet cannot download updates. AWS offers a **NAT gateway** for this. It allows connections from inside to outside, but not the other way:

```text
private server ──► NAT gateway (in a public subnet) ──► internet gateway ──► internet
```

> **⚠️ A NAT gateway costs money for every hour and for the data.** At a price of 0.045 USD per hour, one forgotten gateway costs about 33 USD per month, without any traffic.

This course does not need one: the server is in a public subnet, and the database does not open connections to the internet. In larger projects, app servers often sit in private subnets too, behind a **load balancer** in the public subnets.

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| The server has no public address | `map-public-ip-on-launch` is off | Turn it on, then create the server again |
| Timeout from the internet | The route `0.0.0.0/0` is missing, the subnet is not connected to the route table, or the security group blocks | Check in this order: address, route, security group |
| `InvalidSubnet.Conflict` | The range overlaps with an existing subnet | Choose another range |
| `DependencyViolation` when deleting | Something still uses the resource | Delete servers and databases first |
| `VpcLimitExceeded` | Five VPCs per region is the default limit | Delete unused ones |

## Practice

1. A subnet is called `public-c`, but its route table has only the `local` route. Is it public?
2. How many addresses can be used in a `/26` subnet on AWS?
3. A server in `notes-private-a` wants to open a connection to the database in `notes-private-b`. Is a route needed? Is the connection allowed?
4. Which command shows all rules of the group `notes-db`?

<details>
<summary>Answers</summary>

1. No. The name has no effect; only the route matters.
2. 64 − 5 = 59.
3. The `local` route is always there. The security group still blocks the connection unless the server is in `notes-web`.
4. `aws ec2 describe-security-group-rules --filters "Name=group-id,Values=$DB_SG"`

</details>

## Summary

- A VPC is a private network, and each subnet belongs to one Availability Zone.
- A route to the internet gateway makes a subnet public.
- Databases belong in private subnets, and only the app's security group may reach them.
- NAT gateways are useful, but expensive when forgotten.

**Next:** [ECR for Docker images](02-ecr-for-docker-images.md)
