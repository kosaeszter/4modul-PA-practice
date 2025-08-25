Task: Launch an AWS EC2 instance that runs nginx.

Requirements
Create a new EC2 instance (Ubuntu).
Use an appropriate instance type (e.g., t2.micro).
Configure a security group to allow:
22 (SSH) for remote access.
80 (HTTP) for web traffic.

Use a user data script so that nginx is automatically installed and started when the instance launches.

Example user data script:
#!/bin/bash
apt update -y
apt install -y nginx
systemctl enable nginx
systemctl start nginx

After the instance launches, you should be able to open the instance’s public IP address in a browser and see the nginx welcome page.