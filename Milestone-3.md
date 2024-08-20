# Deploying a Functional Cloud Environment
*Follow Hyperlinks to get to labeled screenshots*

Following the [deployment plan](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-2#deployment-plan):
- Setup the [VPC](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Steps-to-deploy-a-virtual-private-cloud-in-AWS)
- Launch the 4 [EC2 Instances](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Steps-to-deploy-EC2--Instances) into their respective subnets following the diagram and deployment plan
- Setup the [S3 Buckets](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Steps-to-deploy-S3-buckets). Originally the deployment plan was to use IAM roles to control access to the S3 buckets. However because our accounts did not have permission to create new IAM users, we instead restricted access by setting up the bucket policies to only allow access from our VPC endpoint. 

# Testing Functionality
### Validating Proper Network Access
To test if the instance in the public subnet can be connected to, it was connected to through ssh and through http.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/publicssh.png" height="512">

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/publichttptest.png" height="256">

The instances in the private subnet are not able to be accessed through the internet normally. They do not have a public ip and their security group blocks all external connections from outside the VPC, so in order to test that they are functioning, the EC2 instance connect endpoint will be used. The following command will be used:

```awscli
aws ec2-instance-connect ssh --instance-id i-1234567890example --connection-type eice
```

- In testing, it was learned that the accounts we have don't have the IAM permissions to do that, so instead the webserver will be used as our bastion to access the private instances.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/privatessh.png" height="256">

Here you can see that the private server can be ssh into from the public server. Once on the private server it does not have access to internet

### Validating Proper Authentication
Proper authentication for the EC2 instances was tested in the previous section. To test if necessary users can access the S3 buckets, a file was uploaded to them.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s3test.png" height="512">

Testing to ensure only those on the private VPC subnet can access the S3 storage:

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/s3access.png" height="128">

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/m3_documentation/publics3.png" height="128">
