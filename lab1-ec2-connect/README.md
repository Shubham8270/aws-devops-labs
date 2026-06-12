# Lab 1 — Launching & Connecting to EC2 Instances on AWS

> **Region:** Asia Pacific (Mumbai) `ap-south-1` | **Date:** June 2026

---

## Table of Contents

1. [Objective](#objective)
2. [Prerequisites](#prerequisites)
3. [Setup & Instance Launch](#setup--instance-launch)
4. [Connecting — Linux via SSH](#connecting--linux-via-ssh)
5. [Connecting — Windows via RDP](#connecting--windows-via-rdp)
6. [Results & Observations](#results--observations)
7. [Cleanup — Terminating Instances](#cleanup--terminating-instances)
8. [References](#references)

---

## Objective

Launch one Linux and one Windows EC2 instance on AWS, connect to each using the appropriate protocol (SSH for Linux, RDP for Windows), verify both connections, and cleanly terminate both instances to avoid charges.

---

## Prerequisites

| Requirement | Details |
|---|---|
| AWS Account | IAM user with EC2 full access |
| SSH Client | [Xshell](https://www.netsarang.com/en/xshell/) or any SSH client |
| RDP Client | Windows built-in Remote Desktop Connection |
| Key Pair | `.pem` file — download at instance creation time and keep safe |
| Region | ap-south-1 (Mumbai) |

> ⚠️ **Never commit your `.pem` key file or AWS credentials to GitHub.** The `.gitignore` in this repo already blocks them.

---

## Setup & Instance Launch

### Step 1 — Log in to AWS Console

Go to [console.aws.amazon.com](https://console.aws.amazon.com) and set your region to **Asia Pacific (Mumbai)** from the top-right dropdown.

![AWS Console Home](screenshots/01-aws-console-home.png)

---

### Step 2 — Launch the Linux Instance

Navigate to **EC2 → Instances → Launch Instances** and configure:

| Setting | Value |
|---|---|
| Name | `linux_server` |
| AMI | Amazon Linux 2023 |
| Instance Type | `t3.micro` |
| Key Pair | Create a new `.pem` key pair and download it immediately |
| Security Group | Allow SSH (port 22) from your IP only |
| Availability Zone | `ap-south-1a` |

Click **Launch Instance**. You should see a green **Success** banner.

![Linux Instance Launch Success](screenshots/02-linux-instance-launch-success.png)

---

### Step 3 — Launch the Windows Instance

Click **Launch Instances** again and configure:

| Setting | Value |
|---|---|
| Name | `windows_server` |
| AMI | Windows Server (latest) |
| Instance Type | `m7i.flex.large` |
| Key Pair | Same or new key pair (used later to decrypt the Administrator password) |
| Security Group | Allow RDP (port 3389) from your IP only |
| Availability Zone | `ap-south-1b` |

Click **Launch Instance**. Green Success banner confirms launch.

![Windows Instance Launch Success](screenshots/03-windows-instance-launch-success.png)

---

### Step 4 — Verify Both Instances are Running

Go to **EC2 → Instances** and confirm `linux_server` shows **Running** and status checks are initializing/passing.

![Linux Instance Running](screenshots/04-linux-instance-running.png)

---

## Connecting — Linux via SSH

### Step 5 — Get SSH Connection Details

Select `linux_server` → **Connect → SSH client** tab. Note the public DNS shown on screen.

![SSH Client Details](screenshots/05-linux-ssh-client-details.png)

---

### Step 6 — Open Xshell and Enter the Public DNS

Open Xshell, use **Quick Start**, and paste the public DNS of your instance.

![Xshell Quick Start](screenshots/06-xshell-quick-start.png)

---

### Step 7 — Accept the Host Key

On first connection, Xshell shows an **Unknown Host Key** warning with the key fingerprint. Click **Accept and Save** to trust this instance going forward.

![Xshell Host Key Warning](screenshots/07-xshell-host-key-warning.png)

> This is a standard SSH security prompt — it is not an error. Always verify the fingerprint matches what AWS shows if you're on a sensitive environment.

---

### Step 8 — Successful SSH Connection

After accepting the key, the Amazon Linux 2023 ASCII banner confirms you are connected.

```bash
# SSH command format (replace with your actual key name)
chmod 400 "your-key-name.pem"
ssh -i "your-key-name.pem" ec2-user@<your-public-dns>
```

![Xshell Connected to Linux](screenshots/08-xshell-connected-linux.png)

> The `WARNING: The remote SSH server rejected X11 forwarding request` message is harmless — it means the server doesn't have a graphical display configured, which is expected for a headless Linux server.

---

## Connecting — Windows via RDP

### Step 9 — Get RDP Details and Decrypt Password

Select `windows_server` → **Connect → RDP client** tab. The page shows the Public DNS and username (`Administrator`). Click **Get password**, upload your `.pem` key file, and copy the decrypted password.

![Windows RDP Connect Page](screenshots/09-windows-rdp-connect-page.png)

---

### Step 10 — Enter Credentials in RDP Client

Download the **remote desktop file**, open it, and when the Windows Security prompt appears enter:
- **Username:** `Administrator`
- **Password:** (the decrypted password from Step 9)

![RDP Credentials Prompt](screenshots/10-rdp-credentials-prompt.png)

> Never save the RDP password to your local machine on a shared or public computer.

---

## Results & Observations

| Instance | Type | OS | Connection | Result |
|---|---|---|---|---|
| `linux_server` | t3.micro | Amazon Linux 2023 | SSH via Xshell | ✅ Connected |
| `windows_server` | m7i.flex.large | Windows Server | RDP Client | ✅ Connected |

**Key observations:**
- Both instances were placed in the same VPC but different Availability Zones (`ap-south-1a` and `ap-south-1b`)
- Linux uses `.pem` key-based SSH — no password required at login
- Windows uses the `.pem` key only to **decrypt** the Administrator password; actual access is via RDP
- Status checks showed **3/3 checks passed** for both instances before connecting
- The SSH X11 forwarding warning is normal and does not affect functionality

---

## Cleanup — Terminating Instances

> ⚠️ Always terminate instances when done to avoid unexpected AWS charges.

1. Go to **EC2 → Instances**
2. Select the instance → **Instance state → Terminate instance**
3. Confirm termination — state changes to **Shutting down** then **Terminated**

![Instance Termination](screenshots/11-instance-termination.png)

---

## References

- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Connect to Linux instance via SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)
- [Connect to Windows instance via RDP](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/connecting_to_windows_instance.html)
- [Amazon Linux 2023](https://aws.amazon.com/linux/amazon-linux-2023/)
- [EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
- [AWS Free Tier](https://aws.amazon.com/free/)
