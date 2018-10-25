Backing up your Solodev CMS Lite involves creating an S3 bucket to store all necessary backup files, creating an IAM user for credentialed access, logging in via SSH to the EC2 server, modifying the backup scripts to use your unique credentials, and finally running the backup script itself. Before beginning this process, please take note of these prerequisites:

<h2>Prerequisites</h2>
<ul>
	<li>S3 Bucket</li>
	<ul>
	  <li>S3 Bucket Name</li>
	</ul>
	<li>IAM User</h2>
	<ul>
		<li>IAM User ARN</li>
		<li>IAM User Access Key</li>
		<li>IAM User Secret Key</li>
	</ul>
	<li>EC2 Key Pair</li>
	<ul>
		<li>In order to SSH into the server</li>
	</ul>
</ul>