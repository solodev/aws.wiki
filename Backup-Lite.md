Backing up your Solodev CMS Lite involves creating an S3 bucket to store all necessary backup files, creating an IAM user for credentialed access, logging in via SSH to the EC2 server, modifying the backup scripts to use your unique credentials, and finally running the backup script itself. Before beginning this process, please take note of these prerequisites:

<h2>Prerequisites</h2>
<ul>
	<li>IAM User</h2>
	<ul>
		<li>IAM User ARN</li>
		<li>IAM User Access Key</li>
		<li>IAM User Secret Key</li>
	</ul>
	<li>S3 Bucket</li>
	<ul>
		<li>S3 Bucket Name</li>
	</ul>	
	<li>EC2 Key Pair</li>
	<ul>
		<li>In order to SSH into the server</li>
	</ul>
</ul>

<h2>Step 1 - Create New IAM User</h2>
1. Within AWS, navigate to the "Identity and Access Management (IAM)" dashboard
1. Click on "Users"
1. Click on "Add user"
1. On the "Add user" screen:
* Give your user a unique name 
* Make sure "Programmatic access" is selected under Access Type.