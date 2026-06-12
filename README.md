# AWS & DevOps Labs

> A hands-on learning repository covering core AWS services and DevOps practices — built lab by lab.

---

## What is AWS?

**Amazon Web Services (AWS)** is a cloud computing platform provided by Amazon. Instead of buying and maintaining physical servers, you rent computing resources — servers, storage, databases, networking, and more — on-demand over the internet, paying only for what you use.

Think of it like renting electricity from the grid instead of running your own generator. AWS runs the infrastructure; you focus on building.

AWS is the world's largest cloud provider, used by startups, enterprises, and governments globally. It operates across dozens of **Regions** (geographic locations) and **Availability Zones** (isolated data centres within a region), giving you reliability, low latency, and global reach.

---

## Why Use AWS?

| Benefit | What it means for you |
|---|---|
| **No upfront cost** | No need to buy servers — launch what you need, pay per hour/second |
| **Scale instantly** | Add or remove capacity in minutes, not weeks |
| **Global reach** | Deploy in Mumbai, US, Europe, or anywhere with a few clicks |
| **Managed services** | AWS handles hardware, patching, backups for many services |
| **Security built-in** | IAM, encryption, VPCs, security groups — fine-grained access control |
| **Industry standard** | AWS skills are among the most in-demand in tech today |

---

## How AWS Works — Core Concepts

```
Your Laptop / Browser
        │
        ▼
  AWS Management Console  ◄── or CLI / SDK / Terraform
        │
        ▼
  ┌─────────────────────────────────────────────────┐
  │                AWS Region (e.g. ap-south-1)      │
  │  ┌─────────────────┐   ┌─────────────────────┐  │
  │  │  Availability   │   │  Availability       │  │
  │  │  Zone A         │   │  Zone B             │  │
  │  │  (data centre)  │   │  (data centre)      │  │
  │  └─────────────────┘   └─────────────────────┘  │
  └─────────────────────────────────────────────────┘
        │
        ▼
  Services: EC2, S3, IAM, VPC, RDS, Lambda, ECS...
```

**Key terms you'll use every day:**

- **EC2** — Virtual machines (servers) in the cloud
- **S3** — Object storage (think: cloud hard drive for files)
- **IAM** — Identity and Access Management — controls who can do what
- **VPC** — Virtual Private Cloud — your own isolated network on AWS
- **Security Group** — A firewall rule set for your instances
- **Region** — Geographic area (e.g., Mumbai = `ap-south-1`)
- **Availability Zone (AZ)** — Independent data centre within a region (e.g., `ap-south-1a`)

---

## Prerequisites — Before You Start

### Accounts & Access
- [ ] AWS account created ([aws.amazon.com/free](https://aws.amazon.com/free) — free tier available)
- [ ] IAM user created with appropriate permissions (do NOT use root account for labs)
- [ ] MFA enabled on your AWS account

### Tools to Install
- [ ] [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) — manage AWS from terminal
- [ ] [Git](https://git-scm.com/downloads) — version control
- [ ] SSH client — [Xshell](https://www.netsarang.com/en/xshell/) (Windows) or built-in terminal (Mac/Linux)
- [ ] RDP client — built-in on Windows; [Microsoft Remote Desktop](https://apps.apple.com/app/microsoft-remote-desktop/id1295203466) on Mac
- [ ] A code editor — [VS Code](https://code.visualstudio.com/) recommended

### Knowledge Baseline
- Basic understanding of what a server is
- Comfortable using a terminal / command line
- Basic networking concepts (IP address, ports, DNS) — helpful but not mandatory

---

## The DOs and DON'Ts of AWS

### ✅ DO

- **Always terminate** instances when you're done — idle instances cost money
- **Use IAM roles and users** — never use the root account for day-to-day work
- **Restrict security groups** — only open ports you actually need, only to IPs that need access
- **Enable billing alerts** — go to Billing → Budgets and set an email alert (e.g. at $5)
- **Tag your resources** — add Name tags to everything so you know what's what
- **Use the Free Tier** — `t2.micro` and `t3.micro` instances are free tier eligible
- **Keep `.pem` keys safe** — store them securely, never share them

### ❌ DON'T

- **Don't commit secrets to GitHub** — no `.pem` files, no AWS Access Keys, no passwords, no account IDs
- **Don't leave instances running** when you're not using them
- **Don't open port 22 (SSH) or 3389 (RDP) to `0.0.0.0/0`** (the whole internet) — use your IP only
- **Don't use the root account** for anything except billing and account recovery
- **Don't ignore billing** — always check the Cost & Usage dashboard after labs
- **Don't hardcode credentials** in code — use environment variables or IAM roles instead

---

## What to Redact Before Pushing Screenshots

When uploading AWS console screenshots to GitHub, always blur or black-box:

| Sensitive Info | Where It Appears |
|---|---|
| AWS Account ID (12-digit number) | Top-right corner of every console page |
| Instance IDs (`i-xxxxxxxxxxxxxxxxx`) | EC2 instances list and detail pages |
| Public IP addresses | Instance summary panel |
| Private IP addresses | Instance summary panel |
| Public DNS hostnames | Connect page, instance details |
| RDP passwords | Any credential screen |
| Access Keys / Secret Keys | IAM, CLI config |
| Personal email addresses | Account settings, IAM users |

---

## Repository Structure

```
aws-devops-labs/
│
├── README.md                    ← You are here (main homepage)
├── .gitignore                   ← Blocks .pem, credentials, .env, etc.
│
├── lab1-ec2-connect/
│   ├── README.md                ← Lab 1 documentation
│   └── screenshots/
│       ├── 01-aws-console-home.png
│       ├── 02-linux-instance-launch-success.png
│       ├── 03-windows-instance-launch-success.png
│       ├── 04-linux-instance-running.png
│       ├── 05-linux-ssh-client-details.png
│       ├── 06-xshell-quick-start.png
│       ├── 07-xshell-host-key-warning.png
│       ├── 08-xshell-connected-linux.png
│       ├── 09-windows-rdp-connect-page.png
│       ├── 10-rdp-credentials-prompt.png
│       └── 11-instance-termination.png
│
├── lab2-xxx/                    ← Coming soon
│   ├── README.md
│   └── screenshots/
│
└── lab3-xxx/                    ← Coming soon
    ├── README.md
    └── screenshots/
```

---

## Labs Index

| Lab | Topic | Status |
|---|---|---|
| [Lab 1](./lab1-ec2-connect/README.md) | Launch & Connect to EC2 Instances (Linux SSH + Windows RDP) | ✅ Complete |
| Lab 2 | Coming soon | 🔜 |
| Lab 3 | Coming soon | 🔜 |

---

## Useful AWS Links

- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Console](https://console.aws.amazon.com)
- [AWS Documentation](https://docs.aws.amazon.com)
- [AWS CLI Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/index.html)
- [AWS Pricing Calculator](https://calculator.aws)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

---

> **Tip:** Star ⭐ this repo to track your progress and share it as a portfolio of your AWS learning journey.
