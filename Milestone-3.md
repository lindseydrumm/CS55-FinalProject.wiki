# Deploying a Functional Cloud Environment

## VPC: Steps to deploy a virtual private cloud in AWS

### Step 1: Go to Console Home
Navigate to [AWS Console Home](https://us-east-1.console.aws.amazon.com/console/home?region=us-east-1).

### Step 2: Open the Menu
Open the menu from the Console Home.
![Image of Menu](https://github.com/lindseydrumm/CS55-FinalProject/tree/master/m3_documentation/vpc1.png)

### Step 3: Click on All Services
Select "All services" from the menu.

### Step 4: Click on VPC
Find and click on the "VPC" service.

### Step 5: Click on Create VPC
Start creating a new VPC by clicking "Create VPC."

### Step 6: Enter VPC Name
Provide a name for your VPC.

### Step 7: Choose Your VPC CIDR Block
Allocate a CIDR block for your VPC. For a small organization, the default `10.0.0.0/16` is suitable.

### Step 8: Change the Number of Availability Zones
Since this is a small organization meant for testing purposes, set the number of availability zones to 1.

### Step 9: Click on Create VPC
Click on "Create VPC" and leave all other settings as default.

### Step 10: Click on View VPC
After creation, click on "View VPC."

### Step 11: Internet Gateway
An internet gateway is automatically created. Update the route table if necessary.

### Step 12: S3 Endpoint
An endpoint for S3 is automatically created, which will be used to connect S3 storage buckets with the VPC.
