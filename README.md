# AWS VPC Peering — Mini Project

## Overview
Configured and verified private network connectivity between two custom Amazon VPCs using **AWS VPC Peering** without routing traffic over the public internet.

## Architecture & Configuration
- **VPC-A (Requester):** `10.0.0.0/16` (Public Subnet + Bastion Host EC2)
- **VPC-B (Accepter):** `10.1.0.0/16` (Private Subnet + Target EC2)
- **Peering Connection:** Established between VPC-A and VPC-B (`Active` status)
- **Route Tables:** Added bidirectional routes pointing each VPC's destination CIDR block to the `pcx-xxxxxxxx` peering connection ID
- **Security Groups:** Allowed ICMP (Ping) and SSH (`Port 22`) traffic from VPC-A's CIDR range (`10.0.0.0/16`)

## Verification
Connected to the Bastion Host in VPC-A via SSH and successfully pinged/connected to the private IP of the EC2 instance in VPC-B.
