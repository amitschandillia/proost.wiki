
## Table of Contents
 1. [Install and Test Basic Nginx](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let's-Encrypt#install-and-test-basic-nginx)
 2. [Set up Let's Encrypt](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let's-Encrypt#set-up-lets-encrypt)
 3. [Set up Nginx with Additional Configs](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let's-Encrypt#set-up-nginx-with-additional-configs)
	1. [Generate dhparam File](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#generate-dhparam-file)
***
## Sign Up for AWS Free Tier

 1. Visit AWS Free Tier homepage at [https://aws.amazon.com/free](https://aws.amazon.com/free).
 
 2. Follow online instructions. You'll need an email address never used with AWS before.

3. Enter a valid phone number when asked. An automated call will verify this number before account activation. This step may throw an error at times in which case, contact AWS support for manual verification as instructed.

### Create an IAM User

 1. Follow instructions at [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html)

2. Add the following inbound rules to Security Group:
	| Type | Protocol | Port Range | Source   |
|------|----------|------------|----------|
| SSH  | TCP      | 22         | Anywhere |
| HTTP | TCP      | 80         | Anywhere |
|      |          |            |          |
|      |          |            |          |
|      |          |            |          |
|      |          |            |          |