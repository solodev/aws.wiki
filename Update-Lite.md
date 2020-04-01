## Overview

Updating Solodev CMS Lite involves logging into the AWS account associated with the Solodev instance; launching a brand new stack with the latest version; backup the current environment; and restore it to the new stack. 

## Step 1 -- Backup the current environment
Refer to the Backup Lite page for instructions on backing up your Solodev instance. 
Before performing a backup, please take note of the pre-requisites listed below: 

* IAM User
  * IAM User ARN
  * IAM User Access Key
  * IAM User Secret Key

**Note:** Please refer to the **Create a New IAM User** on the Backup Lite page for instructions on creating a user in AWS. 

	


## Step 2 -- Navigate to the AWS marketplace and select Launch CloudFormation 

## Step 3 -- Restore the environment to the new instance