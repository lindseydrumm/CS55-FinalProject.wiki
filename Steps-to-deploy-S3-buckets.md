# S3

### Step 1: Go to Console Home
Navigate to [AWS Console Home](https://us-east-1.console.aws.amazon.com/console/home?region=us-east-1).

### Step 2: Navigate to S3 Service

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s1.png" height="512">

### Step 3: Click Create Bucket

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s2.png" height="512">

### Step 4: Specify a bucket name

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s3.png" height="512">

### Step 5: Ensure Block all Public Access is selected
This prevents the buckets from being accessed without authentication

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s4.png" height="512">

### Step 6: Click Create bucket

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s5.png" height="512">

## Restrict Access to authorized users

### Step 7: From Dashboard select newly created bucket to view its properties

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s6.png" height="512">

### Step 8: Navigate to Permissions tab
<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s7.png" height="512">

### Step 9: Edit Bucket Policy
In the permissions tab click on "Edit" in the Bucket Policy section

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s8.png" height="512">

### Step 10: Add Policy
Click "Add Statement" and use the aws:sourceVPCe condition flag to restrict access to your vpc's endpoint. This denies access to the specified bucket using the specified actions unless the specified gateway endpoint is used.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s9.png" height="512">

The following statement was used:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Allow-access-to-specific-VPC",
            "Effect": "Deny",
            "Principal": "*",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:DeleteObject"
            ],
            "Resource": [
                "arn:aws:s3:::general-backup-cs55",
                "arn:aws:s3:::general-backup-cs55/*"
            ],
            "Condition": {
                "StringNotEquals": {
                    "aws:sourceVpce": "vpce-0d4c8aa54f2a69e8d"
                }
            }
        }
    ]
}
```