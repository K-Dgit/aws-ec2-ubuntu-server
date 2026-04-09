# AWS EC2 Ubuntu Server: Deployment and Administration

**Platform:** AWS EC2 (eu-north-1, Stockholm)
**OS:** Ubuntu Server (Linux)
**Access Method:** AWS Systems Manager (SSM) Fleet Manager, agentless, no open SSH port required
**Author:** KingDavid Oyedemi

---

## Overview

Deployment and ongoing administration of an Ubuntu server on AWS EC2, using AWS-native tooling for secure remote access and management. This project covers instance setup, remote administration via SSM, running Windows applications on Linux using Wine and Xvfb, and server file management via S3.

No public SSH port. All remote access handled through SSM Session Manager, eliminating the attack surface of an exposed port 22.

---

## Architecture

```
Local Machine
      |
      | (AWS Console / SSM Session Manager)
      |
AWS EC2 Instance (eu-north-1)
      |
      |-- Ubuntu Server
      |-- Wine (Windows compatibility layer)
      |-- Xvfb (Virtual framebuffer, headless display)
      |-- Application Server (Windows .exe running on Linux)
      |
AWS S3 (file storage and transfer)
AWS SSM Fleet Manager (remote file management and session access)
```

---

## Key Skills Demonstrated

- EC2 instance provisioning and configuration (region selection, instance type, security groups)
- IAM role assignment for SSM access (no stored SSH keys required)
- Agentless remote administration via AWS Systems Manager Fleet Manager
- Running Windows executables on Linux using Wine
- Headless display configuration using Xvfb (X Virtual Framebuffer)
- Remote file management via SSM and S3
- Security group hardening (no open inbound ports for SSH)
- Server process management and troubleshooting on Ubuntu

---

## Setup Steps

### 1. EC2 Instance Provisioning

- Region: eu-north-1 (Stockholm)
- OS: Ubuntu Server LTS
- Security group: inbound ports restricted, no port 22 open
- IAM role attached: `AmazonSSMManagedInstanceCore` policy for SSM access

### 2. SSM Fleet Manager Configuration

AWS Systems Manager Fleet Manager was used as the primary remote access method. This approach:

- Eliminates the need for an open SSH port (port 22 closed entirely)
- Requires no stored key pairs on the local machine
- Provides file browsing, process management, and terminal access through the AWS Console
- Logs all session activity to CloudWatch for auditability

```bash
# Verify SSM agent is running on the instance
sudo systemctl status amazon-ssm-agent

# Start if not running
sudo systemctl start amazon-ssm-agent
sudo systemctl enable amazon-ssm-agent
```

### 3. Installing Wine (Windows Compatibility Layer)

Wine allows Windows executables (.exe) to run on Linux without a Windows OS.

```bash
# Enable 32-bit architecture support
sudo dpkg --add-architecture i386

# Add Wine repository
sudo mkdir -pm755 /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/winehq-archive.key https://dl.winehq.org/wine-builds/winehq.key
sudo wget -NP /etc/apt/sources.list.d/ https://dl.winehq.org/wine-builds/ubuntu/dists/jammy/winehq-jammy.sources

# Install Wine stable
sudo apt update
sudo apt install --install-recommends winehq-stable -y

# Verify
wine --version
```

### 4. Installing Xvfb (Headless Display)

Windows applications require a display to run. On a headless Linux server there is no monitor. Xvfb creates a virtual framebuffer, a fake display in memory, so the application launches without errors.

```bash
# Install Xvfb
sudo apt install xvfb -y

# Start virtual display on display :1
Xvfb :1 -screen 0 1024x768x16 &

# Set the DISPLAY environment variable so Wine uses it
export DISPLAY=:1
```

### 5. Running the Application

With Wine and Xvfb configured, Windows executables run on the Linux server:

```bash
# Launch Windows application through Wine with virtual display
DISPLAY=:1 wine /path/to/application.exe
```

### 6. S3 File Management

AWS S3 was used for uploading configuration files, transferring assets to the server, and retrieving logs.

```bash
# Copy file from S3 to server
aws s3 cp s3://your-bucket/config-file.cfg /home/ubuntu/app/config-file.cfg

# Upload file from server to S3
aws s3 cp /home/ubuntu/app/output.log s3://your-bucket/logs/output.log

# Sync entire directory
aws s3 sync /home/ubuntu/app/configs/ s3://your-bucket/configs/
```

---

## Challenges and How I Resolved Them

**SSM agent not connecting after launch**
The instance was not appearing in Fleet Manager. Root cause: the IAM role was attached after launch and the SSM agent had already attempted registration. Fixed by restarting the SSM agent after the role was attached.

```bash
sudo systemctl restart amazon-ssm-agent
```

**Wine application crashing on launch**
Initial attempts to run the Windows executable failed with display errors. Root cause: no DISPLAY variable set. Fixed by starting Xvfb first and exporting the DISPLAY variable before running Wine.

**Application hanging after updates**
Configuration file changes occasionally caused the application to hang on restart. Fixed by identifying the process, killing it cleanly, and restarting with updated configs.

```bash
# Find process
ps aux | grep wine

# Kill by PID
kill -9 [PID]

# Restart
DISPLAY=:1 wine /path/to/application.exe
```

---

## Security Approach

| Control | Implementation |
|---|---|
| No open SSH port | Security group blocks port 22 entirely |
| Remote access | AWS SSM Session Manager only |
| Credentials | IAM role on instance, no stored keys |
| Session logging | CloudWatch Logs via SSM |
| File transfer | S3 with IAM-controlled bucket policy |

---

## Tools and Services Used

| Tool / Service | Purpose |
|---|---|
| AWS EC2 | Cloud compute instance |
| AWS SSM Fleet Manager | Remote access and file management |
| AWS S3 | File storage and transfer |
| AWS IAM | Role-based access control |
| Ubuntu Server | Base operating system |
| Wine | Windows application compatibility layer |
| Xvfb | Headless virtual display |
| systemctl | Linux service management |

---

KingDavid Oyedemi | [linkedin.com/in/king-david-tech](https://linkedin.com/in/king-david-tech) | kdoyedemi@gmail.com
