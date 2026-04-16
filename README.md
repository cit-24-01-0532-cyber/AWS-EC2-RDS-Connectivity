# AWS-EC2-RDS-Connectivity
This project demonstrates the practical implementation of a cloud-based database architecture. I successfully deployed an Amazon RDS (MySQL) instance and established a secure connection from an Amazon EC2 Linux server using the MySQL CLI.
# AWS Cloud Database Connectivity Project

This project demonstrates how to securely connect an **Amazon EC2 instance** to an **Amazon RDS (MySQL)** database within the AWS infrastructure.

## Project Overview
The goal was to set up a cloud-based server and a managed database service, then establish a secure connection between them using the MySQL command-line client.

## Tech Stack
- **Cloud Provider:** Amazon Web Services (AWS)
- **Compute:** EC2 (Amazon Linux 2023)
- **Database:** Amazon RDS (MySQL Engine)
- **Connectivity:** VPC Security Groups, MySQL CLI

## Steps Performed

### 1. RDS Instance Configuration
- Created a MySQL database instance on AWS RDS.
- Configured **Public Access** and set up Master credentials.

### 2. EC2 Setup & Security
- Launched an EC2 instance to act as the client.
- Configured **Inbound Rules** in the RDS Security Group to allow traffic on **Port 3306** from the EC2 instance.

### 3. Establishing Connection
- Installed MySQL client on EC2.
- Connected using the command:
  ```bash
  mysql -h <your-rds-endpoint> -u admin -p
  
