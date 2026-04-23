# Introduction-To-Linux

AWS Linux Administration & Monitoring Lab (SOP)
 Project Overview

This project demonstrates how to deploy, manage, and monitor Linux servers on AWS using real-world DevOps practices. It covers EC2 provisioning, SSH access, user and group management, storage configuration, monitoring with Datadog, and system performance testing.

 Technologies Used
AWS EC2
Ubuntu & Debian Linux
Mobaxterm (SSH Client)
AWS EBS, EFS, S3
Datadog (Monitoring & Alerts)
Linux CLI

Architecture Summary
2 EC2 Instances (Ubuntu & Debian)
Public IP access via SSH
Attached EBS volumes
Shared storage using EFS
Monitoring via Datadog

 Step 1: Launch EC2 Instances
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

✅ Repeat same process for Debian server


 Step 2: Connect via SSH (Mobaxterm)
Copy Public IP
Open Mobaxterm → SSH Session
Paste IP address
Enter username (e.g., ubuntu)
Upload downloaded SSH key
Connect

 Step 3: Configure Security Group (Debian Fix)
Go to EC2 → Security Group
Edit Inbound Rules
Set:
Type: All Traffic
Source: 0.0.0.0/0
Save changes

 Step 4: Basic Linux Commands
whoami        # current user
who           # login details
sudo apt update -y

 Step 5: User Management
Create User
sudo adduser monica

Verify User
cat /etc/passwd
sudo cat /etc/shadow

Create User (Alternative)
sudo useradd nique
sudo passwd nique

Change Shell
sudo usermod -s /bin/bash nique

Delete User
sudo userdel username


 Step 6: Group Management
Create Group
sudo groupadd devops

Add User to Group
sudo usermod -aG devops monica

Verify Group
getent group devops

Rename Group
sudo groupmod -n engineers devops

Delete Group
sudo groupdel groupname


 Step 7: System & Network Commands
hostnamectl        # system info
hostname -i        # private IP
curl ifconfig.io   # public IP
top                # CPU usage
free -h            # RAM usage
df -h              # disk usage


 Step 8: Storage Management (EBS)
Go to EC2 → Volumes
Click Create Volume
Attach to Instance

Verify:
lsblk


 Step 9: S3 Bucket Creation
Go to S3
Create bucket
Enter unique name
Select region
Click Create


 Step 10: File & Permission Management
mkdir admin
chmod 736 admin
ls -la
pwd


 Step 11: SSH Configuration (Custom Port)
Edit SSH config:
sudo nano /etc/ssh/sshd_config
Change port to 3000
Update Security Group:
Port: 3000
Source: 0.0.0.0/0
Restart SSH:
sudo systemctl restart ssh


 Step 12: Install Datadog Monitoring
Sign up on Datadog
Copy install script
Run on server:
sudo apt install -y datadog-agent
Confirm:
sudo systemctl status datadog-agent


 Step 13: Monitor System Performance
Navigate to Infrastructure → Hosts
View:
CPU usage
Memory
Processes


 Step 14: Stress Testing
sudo apt install stress -y
stress --cpu 4 --timeout 60

✅ Simulates high CPU load for monitoring validation



 Step 15: Create Monitoring Alerts
Go to Datadog → Monitors
Create CPU Usage Alert
Set threshold (e.g., 80%)
Configure:
Notification email
Alert message


 Step 16: Integrate Slack (Optional)
Go to Datadog → Integrations
Select Slack
Authenticate workspace
Enable notifications


 Step 17: AWS EFS (Shared Storage)
Create EFS
Go to EFS
Create File System
Select VPC & AZ
Mount on EC2
sudo apt install nfs-common -y
cd /mnt
sudo mkdir efs-webserver-02


 Step 18: Multi-Server Monitoring
Install Datadog on both servers
Validate both appear in dashboard
Compare metrics


 Key Learnings
Secure EC2 provisioning and SSH access
Linux user & permission management
AWS storage (EBS, EFS, S3)
Real-time monitoring with Datadog
Alerting and incident response setup
System performance testing


 Conclusion

This project simulates a real-world cloud environment where multiple Linux servers are deployed, managed, monitored, and stress-tested to ensure reliability, performance, and scalability.



















## Notion Link
https://swamp-diadem-74c.notion.site/INTRODUCTION-TO-LINUX-3035e80cc235804ea8f0e20cd89a1ace?source=copy_link
