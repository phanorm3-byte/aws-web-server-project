# aws-web-server-project
AWS EC2 cloud server deployment project
# AWS Cloud Web Server Project

## Overview
This project demonstrates deploying a cloud-based web server using AWS EC2.

## Objectives
- Launch a virtual server in the cloud
- Configure secure remote access (SSH)
- Install and run a web server (Apache)
- Allow web traffic using security groups

## Technologies Used
- AWS EC2
- Linux (Amazon Linux)
- Apache (httpd)

## Steps Performed

### 1. Launched EC2 Instance
- Created a free-tier EC2 instance
- Configured key pair for SSH access

### 2. Connected via SSH
```bash
ssh -i mykey.pem ec2-user@your-public-ip
### 3. Installed Web Server
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
### 4. Created web page
cd /var/www/html
sudo nano index.html
added: <h1>Company Internal System</h1>
<p>System running successfully</p>
### 5. Configured Security Groups

Allowed:

Port 22 (SSH)
Port 80 (HTTP)
Results
Successfully hosted a live website using a public IP address
Verified external access through browser
Screenshots
<img width="1440" height="900" alt="COMMANDS USED" src="https://github.com/user-attachments/assets/eea29ea7-ac75-4446-9449-fad571897691" />
<img width="1440" height="900" alt="AWS INSTANCE RUNNING" src="https://github.com/user-attachments/assets/0513aad6-62d2-4c3e-89ce-8d706f88f2b4" />
