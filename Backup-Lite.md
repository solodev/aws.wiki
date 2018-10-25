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

<h2>Step 1 - Create a New IAM User</h2>
<ol>
	<li>Within AWS, navigate to the "Identity and Access Management (IAM)" dashboard</li>
	<li>Click on "Users"</li>
	<li>Click on "Add user"</li>
	<li>On the "Add user - 1" screen:</li>
	<ol>
		<li>Give your user a unique name</li>
		<li>Select "Programmatic access" under Access Type</li>
		<li>Click on the "Next: Permissions" button to continue</li>
	</ol>
	<li>On the "Add user - 2" screen:</li>
	<ol>
		<li>Leave all options set to their defaults under "Set permissions"</li>
		<li>Leave all options set to their defaults under "Set permissions boundary"</li>
		<li>Click on the "Next: Review" button to continue</li>
	</ol>
	<li>On the "Add user - 3" screen:</li>
	<ol>
		<li>Click on the "Create user" button to continue</li>
	</ol>
	<li>On the "Add user - 4" screen:</li>
	<ol>
		<li>Copy/save the "Access key ID" <strong>(This will be needed later)</strong></li>
		<li>Copy/save the "Secret access key" <strong>(This will be needed later)</strong></li>
		<li>Click "Close" to return the the Users screen</li>
	</ol>
	<li>Click on the user account you just created</li>
	<li><li>Copy/save the "User ARN" <strong>(This will be needed later)</strong></li>
</ol>