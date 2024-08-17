# Deploying a Functional Cloud Environment

## VPC: Steps to deploy a virtual private cloud in AWS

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
