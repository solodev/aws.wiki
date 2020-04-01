## Overview

Updating Solodev CMS Lite involves logging into the AWS account associated with the Solodev instance; launching a brand new stack with the latest version; backup the current environment; and restore it to the new stack. 

## Step 1 -- Backup the current environment
Refer to the Backup Lite page for instructions on backing up your Solodev instance. 
Before performing a backup, please take not of the pre-requisites listed below: 

<h3>Prerequisites</h3>
<ul>
	<li>IAM User</h2>
	<ul>
		<li>IAM User ARN</li>
		<li>IAM User Access Key</li>
		<li>IAM User Secret Key</li>
	</ul>
**Note:** Please refer to the **Create a New IAM User** on the Backup Lite page for instructions on creating a user in AWS. 

	<li>S3 Bucket</li>
	<ul>
		<li>S3 Bucket Name</li>
	</ul>	
	<li>EC2 Key Pair</li>
	<ul>
		<li>In order to SSH into the server</li>
		<li>This should be the same Key Pair selected when originally installing the software</li>
	</ul>
</ul>


## Step 2 -- Navigate to the AWS marketplace and select Launch CloudFormation 

## Step 3 -- Restore the environment to the new instance