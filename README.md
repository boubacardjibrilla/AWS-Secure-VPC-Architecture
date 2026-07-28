# AWS VPC Lab - Public & Private Subnets with NAT Gateway and VPC Endpoint

A hands-on AWS networking project demonstrating how to build a secure Virtual Private Cloud (VPC) architecture using public and private subnets, a Bastion Host (Jump Server), NAT Gateway, and an Amazon S3 Gateway VPC Endpoint.

This project follows AWS networking best practices by isolating backend resources in a private subnet while allowing secure administration through a Jump Server.

---

# Architecture

![Architecture](architecture.png)

---

# Project Overview

This lab demonstrates how to:

- Create a custom Amazon VPC
- Configure Public and Private Subnets
- Create and attach an Internet Gateway
- Configure Route Tables
- Deploy a NAT Gateway with an Elastic IP
- Launch a Bastion Host (Jump Server)
- Launch a private EC2 Database Server
- Configure Security Groups
- Connect to the private server through the Bastion Host
- Create an Amazon S3 Gateway VPC Endpoint
- Access Amazon S3 privately without using the Internet

---

# AWS Services Used

- Amazon VPC
- Amazon EC2
- Internet Gateway (IGW)
- NAT Gateway
- Elastic IP
- Route Tables
- Security Groups
- Amazon S3
- Gateway VPC Endpoint
- Amazon Linux / Ubuntu
- SSH

---


# Network Configuration

## VPC

```
CIDR: 192.168.0.0/16
```

## Public Subnet

```
192.168.1.0/24
```

## Private Subnet

```
192.168.2.0/24
```

---

# Route Tables

## Public Route Table

| Destination | Target |
|-------------|--------|
| 192.168.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

---

## Private Route Table

| Destination | Target |
|-------------|--------|
| 192.168.0.0/16 | Local |
| 0.0.0.0/0 | NAT Gateway |

---

# Project Workflow

## Step 1

Create a custom Amazon VPC.

---

## Step 2

Create:

- Public Subnet
- Private Subnet

---

## Step 3

Create and attach an Internet Gateway.

---

## Step 4

Create the Public Route Table.

Associate it with the Public Subnet.

---

## Step 5

Allocate an Elastic IP.

---

## Step 6

Create a NAT Gateway inside the Public Subnet.

---

## Step 7

Create the Private Route Table.

Associate it with the Private Subnet.

---

## Step 8

Launch the Bastion Host (Jump Server) inside the Public Subnet.

---

## Step 9

Launch the Database Server inside the Private Subnet.

The Database Server does not have a public IP.

---

## Step 10

Configure Security Groups.

### Jump Server

- SSH (22) from your public IP

### Database Server

- SSH (22) from the Bastion Host Security Group

---

## Step 11

Connect to the Bastion Host using SSH.

```bash
ssh ubuntu@PUBLIC_IP
```

---

## Step 12

Connect to the Database Server.

```bash
ssh ubuntu@PRIVATE_IP
```

---




```

The traffic reaches Amazon S3 through the VPC Endpoint instead of the Internet.

---


# Skills Demonstrated

- Amazon VPC
- Public & Private Networking
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Bastion Host
- Amazon EC2
- Amazon S3
- Gateway VPC Endpoint
- SSH
- AWS Networking
- Cloud Security
- Network Architecture

---

# Learning Outcomes

Through this project, I learned how to:

- Design a secure AWS VPC architecture
- Deploy public and private subnets
- Configure Internet Gateway and NAT Gateway
- Secure private instances using a Bastion Host
- Configure Route Tables
- Implement Amazon S3 Gateway VPC Endpoints
- Enable private AWS service communication
- Apply AWS networking best practices

---

# Repository Structure

```
AWS-VPC-NAT-Gateway-VPC-Endpoint-Lab
│
├── architecture.png
├── README.md
│
├── screenshots/
│   ├── 01-create-vpc.png
│   ├── 02-create-igw.png
│   ├── 03-create-subnets.png
│   ├── 04-create-nat-gateway.png
│   ├── 05-create-public-route-tables.png
│   ├── 06-create-private-route-tables.png
│   ├── 07-security-group.png
│   ├── 08-launch-db-server.png
│   ├── 09-launch-Jump-Server.png
│   ├── 10-connect-from-jump-server-to-db-server.png

```

---

# Author

**Boubacar Djibrilla**

Cloud Engineer | AWS Solutions Architect | DevOps Engineer

GitHub:
https://github.com/boubacardjibrilla

---

# License

This project is created for educational and portfolio purposes.