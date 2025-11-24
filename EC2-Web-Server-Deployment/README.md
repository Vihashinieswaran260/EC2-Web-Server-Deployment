## EC2 Web Server Deployment Project

This project demonstrates how to launch an EC2 instance, install the Apache web server via SSH, deploy a sample webpage, and terminate the instance after verifying deployment.

# Project Overview

This project covers:

Launching an Amazon EC2 instance

Connecting using EC2 Instance Connect (browser-based SSH)

Installing Apache web server

Deploying a sample webpage

Stopping and terminating the instance

Capturing logs & screenshots

# Architecture Diagram

If you have a diagram, add it here:

architecture-diagram.png

If you don’t have one, you can remove this section.

# Tech Used

AWS EC2

Amazon Linux 2023

Apache HTTP Server (httpd)

Security Groups (inbound HTTP & SSH)

SSH – EC2 Instance Connect

# Steps Performed

1️. Launch EC2 Instance

AMI: Amazon Linux 2023

Instance type: t2.micro (Free Tier)

Storage: 8 GB

Security Group:

Allow HTTP (80)

Allow SSH (22)

2️. Connect Using EC2 Instance Connect

Used EC2 Instance Connect from the AWS Console to open a browser-based SSH terminal.

3️. Install Apache

Commands used:

sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd

4️. Deploy Webpage
echo "<h1>Welcome to my AWS EC2 Web Server</h1>" | 
sudo tee /var/www/html/index.html

5️. Test Webpage

Open in browser:

http://<http://13.222.109.198/>

Expected output:

   Welcome to my AWS EC2 Web Server

6️. Stop & Terminate Instance

After verifying the webpage:

Stopped the instance

Terminated the instance to avoid extra billing

# Screenshots

All screenshots are stored in the Screenshots/ folder:

• 01-ec2-instance-launched.png

• 02-ec2-ssh-connected.png

• 03-apache-installed.png

• 04-apache-service-running.png

• 05-webpage-loaded.png

• 06-ec2-instance-stopping.png

• 07-ec2-instance-terminated.png