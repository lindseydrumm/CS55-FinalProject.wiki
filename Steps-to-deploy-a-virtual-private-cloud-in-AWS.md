# VPC: Steps to deploy a virtual private cloud in AWS

### Step 1: Go to Console Home
Navigate to [AWS Console Home](https://us-east-1.console.aws.amazon.com/console/home?region=us-east-1).

### Step 2: Open the Menu
Open the menu from the Console Home.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc1.png" height="512">

### Step 3: Click on All Services
Select "All services" from the menu.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc13.png" height="512">

### Step 4: Click on VPC
Find and click on the "VPC" service.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc2.png" height="512">

### Step 5: Click on Create VPC
Start creating a new VPC by clicking "Create VPC."

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc3.png" height="512">

### Step 6: Enter VPC Name
Provide a name for your VPC.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc4.png" height="512">

### Step 7: Choose Your VPC CIDR Block
Allocate a CIDR block for your VPC. For a small organization, the default `10.0.0.0/16` is suitable.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc5.png" height="512">

### Step 8: Change the Number of Availability Zones
Since this is a small organization meant for testing purposes, set the number of availability zones to 1.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc8.png" height="512">

### Step 9: Click on Create VPC
Click on "Create VPC" and leave all other settings as default.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc9.png" height="512">

### Step 10: Click on View VPC
After creation, click on "View VPC."

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc10.png" height="512">

### Step 11: Internet Gateway
An internet gateway is automatically created. Update the route table if necessary.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc11.png" height="512">

### Step 12: S3 Endpoint
An endpoint for S3 is automatically created, which will be used to connect S3 storage buckets with the VPC.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc12.png" height="512">

## Adding an EC2 Instance Connect Endpoint
*Discovered in testing that this will not work because our accounts do not have tunnel IAM permissions*

In order to actually be able to connect to the private subnet, we will be using an EC2 instance connect endpoint. This will allow us to connect to ec2 instances within the private subnet without needing to expose them to the internet. These connection will also be logged in cloudwatch which will be monitored by our automated lambda security functions

### Step 1: Navigate to Endpoint dashboard
Click on "Endpoints" in the sidebar when in VPC services

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/i1.png" height="512">

### Step 2: Click on Create Endpoint and select EC2 Instance Connect

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/i2.png" height="512">

### Step 3: Select your VPC and Subnet. Then click create Endpoint

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/i3.png" height="512">

