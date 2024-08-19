# EC2: Steps to deploy EC2 instances into virtual private cloud

### Step 1: Go to Console Home
Navigate to [AWS Console Home](https://us-east-1.console.aws.amazon.com/console/home?region=us-east-1).

### Step 2: Open the Menu
Open the menu from the Console Home.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/vpc1.png" height="512">

### Step 3: Click on All Services
Select "All services" from the menu

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec21.png" height="512">

### Step 4: Click on EC2
Find and click on the "EC2" service

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec22.png" height="512">

### Step 5: Click on Instances
Find and click on "Instances" in the sidebar

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec23.png" height="512">

### Step 6: Click on Launch instances

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec4.png" height="512">

### Step 7: Enter a name for your ec2 instance
For this example, I will be launching a web server, so I will use the name "Web Server"

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec5.png" height="512">

### Step 8: Choose an AMI
The AMI provides a preinstalled operating system and applications. Choose one that suits your needs. I will be using Amazon Linux as it has all the necessary basic features required for the project.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec6.png" height="512">

### Step 9: Select a key pair to use to login
Using a key pair for login increases security of your instance

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec7.png" height="512">

### Step 10: Configure Network Settings
Click on Edit. Then choose the VPC and subent you want to deploy your instance into. I will be deploying this instance into the a VPC created for the final project, and since it is a web server, it will be deployed into the public subnet

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec8.png" height="512">

### Step 11: Create Security Group
Security groups control who can access your server and through what ports. Click on "Add Rule" to add restrictions on who can access the ec2 instance. I will be configuring the security groups of my instances according to the following table:


| **Instance/Resource**                       | **Inbound Rules**                                                                                                                                 | **Outbound Rules**                                                               | **Purpose/Notes**                                                                                                         |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Web Server EC2 (Public Subnet)**           | - HTTP (Port 80) from `0.0.0.0/0`<br>- HTTPS (Port 443) from `0.0.0.0/0`<br>- SSH (Port 22) from `<Trusted IP>/32`                            | - Allow All Traffic (`0.0.0.0/0`)                                                | Public-facing web server. SSH restricted to specific IP.                                                                  |
| **Engineering Dev EC2 (Private Subnet)**     | - Custom App Ports (e.g., 8080, 3000) from `10.0.0.0/16`<br>- SSH (Port 22) from `10.0.0.0/16`                                                    | - Allow All Traffic (`0.0.0.0/0`)                                                | Internal development server. Restrict inbound to internal VPC IPs.                                                        |
| **HR Records Mgmt EC2 (Private Subnet)**     | - DB Access (e.g., Port 5432, 3306) from `10.0.0.0/16`<br>- SSH (Port 22) from `10.0.0.0/16`                                                      | - Allow All Traffic (`0.0.0.0/0`)                                                | Manages sensitive HR data. Strict inbound rules with internal IP restrictions.                                             |
| **IT Management EC2 (Private Subnet)**       | - Management Tools Ports (e.g., 8080) from `10.0.0.0/16`<br>- SSH (Port 22) from `10.0.0.0/16`                                                    | - Allow All Traffic (`0.0.0.0/0`)                                                | IT management tasks. Limit access to specific internal IP ranges.                                                         |
| **Lambda Functions**                        | - No inbound rules                                                                                                                               | - Allow Specific Outbound Traffic to S3, DynamoDB, or other AWS services         | Used for monitoring, logging, and automated responses. Outbound access to necessary AWS services.                         |
| **S3 Buckets (HR Documents, General Backup)**| - N/A (S3 doesn’t use security groups)                                                                                                           | - N/A (Managed through bucket policies)                                          | Secure access through IAM roles and bucket policies. No direct security group association.                                 |

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec9.png" height="512">

### Step 12: Click on Launch Instance

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/ec10.png" height="512">
