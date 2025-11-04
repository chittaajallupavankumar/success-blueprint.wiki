`
#!/bin/bash

# Update all packages
sudo yum update -y

# Download Jenkins repo file
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo

# Import Jenkins GPG key
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key

# Upgrade system packages
sudo yum upgrade -y

# Install Amazon Corretto 21 (Java)
sudo yum install java-21-amazon-corretto -y

# Install Jenkins
sudo yum install jenkins -y

# Enable Jenkins to start at boot
sudo systemctl enable jenkins

# Start Jenkins service
sudo systemctl start jenkins

# Show Jenkins service status
sudo systemctl status jenkins

# Add memory to Server
sudo mount -o remount,size=2G /tmp/
`