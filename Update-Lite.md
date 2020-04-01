## Overview

Updating Solodev CMS Lite involves logging into the AWS account associated with the Solodev instance; launching a brand new stack with the latest version; backup the current environment; and restore it to the new stack. 

## Step 1 -- Backup the current environment
Refer to the [Backup Lite](https://github.com/solodev/aws/wiki/Backup-Lite) page for instructions on backing up your Solodev instance. 
Before performing a backup, please take note of the pre-requisites listed below: 

### Prerequisites

* IAM User
  * IAM User ARN.
  * IAM User Access Key.
  * IAM User Secret Key.

**Note:** Please refer to the **Create a New IAM User** on the Backup Lite page for instructions on creating a user in AWS. 

* S3 Bucket
  * S3 Bucket Name.

**Note:** Please refer to the Create a New S3 Bucket on the Backup Like page for instructions on creating an S3 Bucket. 

* [EC2 Key Pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
  * In order to SSH into the server.
  * This should be the same Key Pair selected when orginally installing the software.
	


## Step 2 -- Navigate to the AWS marketplace and select Launch CloudFormation 

## Step 3 -- Restore the environment to the new instance