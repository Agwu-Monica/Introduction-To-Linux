# Introduction-To-Linux

------------------------------------------------------------------------------------------------

## AWS Linux Administration & Monitoring Lab (SOP)

 Project Overview

This project demonstrates how to deploy, manage, and monitor Linux servers on AWS using real-world DevOps practices. It covers EC2 provisioning, SSH access, user and group management, storage configuration, monitoring with Datadog, and system performance testing.

---------------------------------------------------------------------------------------------------

## Technologies Used

AWS EC2

Ubuntu & Debian Linux

Mobaxterm (SSH Client)

AWS EBS, EFS, S3

Datadog (Monitoring & Alerts)

Linux CLI

--------------------------------------------------------------------------------------

## Architecture Summary

2 EC2 Instances (Ubuntu & Debian)

Public IP access via SSH

Attached EBS volumes

Shared storage using EFS

Monitoring via Datadog

--------------------------------------------------------------------------------------

## Step 1: Launch EC2 Instances

Log in to AWS Console

Search for EC2

Select Region

Click Launch Instance

Configure:

Name: ubuntu-server

OS: Ubuntu

Instance Type: t3.micro

Key Pair: Create new (download locally)

Security Group: Allow SSH (0.0.0.0/0)

Storage: 8GB gp3

Enable Auto-assign Public IP

Launch Instance

### Repeat same process for Debian server

---------------------------------------------------------------------------------------

<img width="1364" height="557" alt="aws linux 1" src="https://github.com/user-attachments/assets/635ba509-a012-4385-a275-507b1f436946" />

----------------------------------------------------------------------------------------

## Step 2: Connect via SSH (Mobaxterm)

Copy Public IP

Open Mobaxterm → SSH Session

Paste IP address

Enter username (e.g., ubuntu)

Upload downloaded SSH key

Connect

---------------------------------------------------------------------------------

<img width="982" height="586" alt="aws linux 5" src="https://github.com/user-attachments/assets/ee0f9b2d-4fe2-4b61-b008-d5ce2551700f" />

---------------------------------------------------------------------------------

## Step 3: Configure Security Group (Debian Fix)

Go to EC2 → Security Group

Edit Inbound Rules

Set:
Type: All Traffic
Source: 0.0.0.0/0

Save changes

-----------------------------------------------------------------------------------

<img width="1355" height="550" alt="aws linux 21" src="https://github.com/user-attachments/assets/c32d275d-4eaf-487b-b699-ce2b2e721f4a" />

------------------------------------------------------------------------------

## Step 4: Basic Linux Commands

whoami        # current user

who           # login details

sudo apt update -y

---------------------------------------------------------------------------------

## Step 5: User Management

Create User

sudo adduser monica

### Verify User

cat /etc/passwd

sudo cat /etc/shadow

### Create User (Alternative)

sudo useradd nique

sudo passwd nique

### Change Shell

sudo usermod -s /bin/bash nique

### Delete User

sudo userdel username

------------------------------------------------------------------------

## Step 6: Group Management

Create Group

sudo groupadd devops

### Add User to Group

sudo usermod -aG devops monica

### Verify Group

getent group devops

### Rename Group

sudo groupmod -n engineers devops

### Delete Group

sudo groupdel groupname

------------------------------------------------------------------------

## Step 7: System & Network Commands

hostnamectl        # system info

hostname -i        # private IP

curl ifconfig.io   # public IP

top                # CPU usage

free -h            # RAM usage

df -h              # disk usage

-----------------------------------------------------------------------------------

<img width="959" height="255" alt="aws linux 25" src="https://github.com/user-attachments/assets/d3f8bb8e-7661-4151-aa60-cbd6c2aa9739" />

--------------------------------------------------------------------------------------------------

## Step 8: Elastic Block Storage (EBS)

Go to EC2 → Volumes

Click Create Volume

Attach to Instance

--------------------------------------------------------------------------

<img width="1364" height="577" alt="image" src="https://github.com/user-attachments/assets/a9fc0297-0fe7-4d1f-bff6-41c7b4b59830" />

---------------------------------------------------------------------------

### Verify:

lsblk

-----------------------------------------------------------------------------

## Step 9: Simple Storage Service (S3) Bucket Creation

Go to S3

Create bucket

Enter unique name

Select region

Click Create

-----------------------------------------------------------------------------------

<img width="1299" height="566" alt="image" src="https://github.com/user-attachments/assets/5e0367a9-33df-49c4-86fa-ca1b0017e6d5" />

------------------------------------------------------------------------------------------

## Step 10: File & Permission Management

mkdir admin

chmod 736 admin

ls -la

pwd

-----------------------------------------------------------------------------------------

## Step 11: SSH Configuration (Custom Port)

Edit SSH config:


sudo nano /etc/ssh/sshd_config

Change port to 3000

Update Security Group:

Port: 3000

Source: 0.0.0.0/0

Restart SSH:

sudo systemctl restart ssh

------------------------------------------------------------------------

<img width="531" height="446" alt="aws linux 12" src="https://github.com/user-attachments/assets/cf09fb1f-c398-42a6-aa5b-4502fa7ebd23" />

---------------------------------------------------------------------------------

## Step 12: Install Datadog Monitoring

Sign up on Datadog

Copy install script

Run on server:

sudo apt install -y datadog-agent

Confirm:

sudo systemctl status datadog-agent

----------------------------------------------------------------------

<img width="927" height="579" alt="aws linux 27" src="https://github.com/user-attachments/assets/f6ecb1ce-31c1-4b55-b0a7-d1bb3e9f3a32" />

---------------------------------------------------------------------------------------

<img width="978" height="618" alt="aws linux 29" src="https://github.com/user-attachments/assets/2a2f11c1-a091-4d2c-9945-d4adb5abe120" />

-----------------------------------------------------------------------------------

<img width="916" height="585" alt="image" src="https://github.com/user-attachments/assets/81dcd04e-c946-48ca-8db4-6b42d1b8e45b" />

----------------------------------------------------------------------------

## Step 13: Monitor System Performance

Navigate to Infrastructure → Hosts

View:

CPU usage

Memory

Processes

---------------------------------------------------------------------

## Step 14: Stress Testing

sudo apt install stress -y

stress --cpu 4 --timeout 60

-----------------------------------------------------------------------------------------

## Simulates high CPU load for monitoring validation

---------------------------------------------------------------------------------

## Step 15: Create Monitoring Alerts

Go to Datadog → Monitors

Create CPU Usage Alert

Set threshold (e.g., 80%)

Configure:

Notification email

Alert message

-----------------------------------------------------------------------------------------

## Step 16: Integrate Slack (Optional)

Go to Datadog → Integrations

Select Slack

Authenticate workspace

Enable notifications

-----------------------------------------------------------------------------

## Step 17: AWS EFS (Elastic File System)

Create EFS

Go to EFS

Create File System

Select VPC


### Mount on EC2

sudo apt install nfs-common -y

cd /mnt

sudo mkdir efs-webserver-02

----------------------------------------------------------------------------------

<img width="756" height="610" alt="image" src="https://github.com/user-attachments/assets/b7f56693-a6d7-4e3b-8f38-594d99cb4a12" />

----------------------------------------------------------------------------------

## Step 18: Multi-Server Monitoring

Install Datadog on both servers

Validate both appear in dashboard

Compare metrics

---------------------------------------------------------------------------------

## Key Learnings
Secure EC2 provisioning and SSH access
Linux user & permission management
AWS storage (EBS, EFS, S3)
Real-time monitoring with Datadog
Alerting and incident response setup
System performance testing

---------------------------------------------------------------------------------------------------

## Conclusion
This project simulates a real-world cloud environment where multiple Linux servers are deployed, managed, monitored, and stress-tested to ensure reliability, performance, and scalability.

-----------------------------------------------------------------------------------------------------

## Notion Link
https://swamp-diadem-74c.notion.site/INTRODUCTION-TO-LINUX-3035e80cc235804ea8f0e20cd89a1ace?source=copy_link

-----------------------------------------------------------------------------------------------

## Author

Monica Agwu

Cloud Engineering and DevOps

https://www.linkedin.com/in/agwumonica/

