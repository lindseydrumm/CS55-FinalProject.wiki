# Deploying a Functional Cloud Environment
*Follow Hyperlinks to get to labeled screenshots*
- Setup the [VPC](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Steps-to-deploy-a-virtual-private-cloud-in-AWS)
- Launch the 4 [EC2 Instances](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Steps-to-deploy-EC2--Instances) into their respective subnets following the diagram and deployment plan
- Setup the [S3 Buckets](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Steps-to-deploy-S3-buckets). Originally the deployment plan was to use IAM roles to control access to the S3 buckets. However because our accounts did not have permission to create new IAM users, we instead restricted access by setting up the bucket policies to only allow access from our VPC endpoint. 

# Testing Functionality