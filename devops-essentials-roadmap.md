# 🚀 DevOps Essentials Roadmap

| Unit | Topic | What students build |
| :---: | --- | --- |
| 1 | [DevOps and Linux](#unit-1-devops-and-linux) | A script that installs and starts the app |
| 2 | [Networking and Scripting](#unit-2-networking-and-scripting) | A Python health-check script |
| 3 | [Docker Basics](#unit-3-docker-basics) | A Docker image of the app |
| 4 | [Docker in Practice](#unit-4-docker-in-practice) | An app and database that start with one command |
| 5 | [CI/CD with GitHub Actions](#unit-5-cicd-with-github-actions) | A pipeline that blocks bad code |
| 6 | [AWS Basics](#unit-6-aws-basics) | A live app on a public URL |
| 7 | [Deploying on AWS](#unit-7-deploying-on-aws) | Automatic deployment to AWS |
| 8 | [Terraform](#unit-8-terraform) | AWS servers created from code |
| 9 | [Kubernetes Basics](#unit-9-kubernetes-basics) | The app running on Kubernetes |
| 10 | [Kubernetes in Practice](#unit-10-kubernetes-in-practice) | Scaling, updates and rollback |
| 11 | [Monitoring](#unit-11-monitoring) | A dashboard and an alert |
| 12 | [Final Project](#unit-12-final-project) | A complete DevOps project |

---

## Unit 1: DevOps and Linux

- What DevOps is and its lifecycle (with SDLC and Agile)
- Files, folders and permissions
- Processes and services
- Installing packages
- Editing files with Vim or Nano
- Bash basics
- Git and GitHub (quick revision)

---

## Unit 2: Networking and Scripting

- IP addresses, ports and DNS
- TCP/IP model and basic subnetting
- HTTP, HTTPS and SSH
- Firewalls and reverse proxies
- Fixing common network problems
- Python scripting through code samples (other options: Ruby, Go)

---

## Unit 3: Docker Basics

- What microservices are
- Containers vs virtual machines
- Images and containers
- Writing a Dockerfile
- Ports, volumes and logs

---

## Unit 4: Docker in Practice

- Docker Compose
- Container networks
- Making images smaller
- Basic image security

---

## Unit 5: CI/CD with GitHub Actions

- What CI/CD is
- Build, test and deploy stages
- Keeping secrets safe
- Security scanning
- Jenkins (short demo)

---

## Unit 6: AWS Basics

- What cloud is, using AWS (alternatives: Azure, Google Cloud)
- IAM users and roles
- EC2 servers and security groups
- S3 storage
- Billing and budget alerts

---

## Unit 7: Deploying on AWS

- VPC and subnets
- ECR for Docker images
- RDS for databases
- CloudWatch for logs

---

## Unit 8: Terraform

- Infrastructure as code with Terraform (alternative: Pulumi)
- `plan`, `apply` and `destroy`
- Variables and state
- Ansible (short demo; alternatives: Puppet, Chef)

---

## Unit 9: Kubernetes Basics

- Why we need Kubernetes
- How a cluster works
- Pods, Deployments and Services
- Writing YAML files
- Common `kubectl` commands: `apply`, `get`, `logs` and `delete`

---

## Unit 10: Kubernetes in Practice

- ConfigMaps and Secrets
- Health checks
- Scaling
- Rolling updates and rollback

---

## Unit 11: Monitoring

- Metrics and logs
- Prometheus and Grafana
- Dashboards and alerts
- What to do when something breaks

---

## Unit 12: Final Project

Teams of two or three build this with a different app, starting after Unit 8.

- [ ] A Dockerfile and Docker Compose setup
- [ ] A GitHub Actions pipeline
- [ ] AWS servers created and removed with Terraform
- [ ] A Kubernetes deployment (Minikube is fine)
- [ ] A monitoring dashboard
- [ ] A README with a simple architecture diagram
