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
		<li>This should be the same Key Pair selected when originally installing the software</li>
	</ul>
</ul>

<h2>Step 1 - Create a New IAM User</h2>
<ol>
	<li>Within your AWS account, navigate to the "Identity and Access Management (IAM)" dashboard</li>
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
	<li>Copy/save the "User ARN" <strong>(This will be needed later)</strong></li>
</ol>

<h2>Step 2 - Create a New S3 Bucket</h2>
<ol>
	<li>Within your AWS account, navigate to the "Amazon S3" dashboard</li>
	<li>Click on the "+ Create bucket" button</li>
	<li>Give your button a DNS-compliant name (all lower case, dashes instead of spaces, etc.)</li>
	<li>Select the region of your bucket</li>
	<li>Click the "Next" button to continue</li>
	<li>On the "Configure options" screen:</li>
	<ol>
		<li>Configure advanced options (although defaults are recommended)</li>
		<li>Click "Next" to continue</li>
	</ol>
	<li>On the "Set permissions" screen:</li>
	<ol>
		<li>Configure advanced options (although defaults are recommended)</li>
		<li>Click "Next" to continue</li>
	</ol>
	<li>Review your options and click on the "Create bucket" button to continue</li>
	<li>You will return tot he "Amazon S3" dashboard; click on the bucket you just created</li>
	<li>Under the "Permissions" tab, click on the "Bucket Policy" button</li>
	<li>Copy and paste the following code into the Bucket policy editor (the following code can also be found the EC2 server for the CMS at "/root/s3-backup-bucket.policy")</li>
<pre>
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Backup Permssions",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "IAM-USER-ARN"
                ]
            },
            "Action": [
                "s3:PutObject",
                "s3:GetObject"
            ],
            "Resource": "arn:aws:s3:::BUCKET-NAME/*"
        },
        {
            "Sid": "Backup Permssions 2",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "IAM-USER-ARN"
                ]
            },
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::BUCKET-NAME"
        }
    ]
}
</pre>
	<ol>
		<li>Replace all instances of "IAM-USER-ARN" with the User ARN collected in Step 1 - Create a New IAM User</li>
		<li>Replace all instances of "BUCKET-NAME" with the bucket name you created in Step 2 - Create a New S3 Bucket</li>
		<li>Once changed, your bucket policy code should look like:</li>
<pre>
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Backup Permssions",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::893612263489:user/solodev-cms-lite-user"
                ]
            },
            "Action": [
                "s3:PutObject",
                "s3:GetObject"
            ],
            "Resource": "arn:aws:s3:::solodev-cms-lite-bucket/*"
        },
        {
            "Sid": "Backup Permssions 2",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::893612263489:user/solodev-cms-lite-user"
                ]
            },
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::solodev-cms-lite-bucket"
        }
    ]
}
</pre>		
		<li>Click "Save" to set the new bucket policy</li>
		<li>If you encounter an error saving, double check that your values have the correct spelling and attributes</li>
	</ol>	
</ol>

<h2>Step 3 - Modify the Server's Backup Script</h2>
<ol>
	<li>Refer to the "SSH Into an EC2 Server" on the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Common-Tasks-&-Commands">Common Tasks & Commands</a> page for instructions on connecting to the server through an SSH client
	<li>Once connected, assume admin rights by running "sudo bash"</li>
	<li>Edit the primary backup script located at "/etc/duply/backup/conf" (refer to the "Editing Files on the Server with Vi" on the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Common-Tasks-&-Commands">Common Tasks & Commands</a> page for instructions on how to edit with a SSH client)</li>
	<ol>
		<li>The lines that need to be updated are located at the bottom of the file:</li>
<pre>
TARGET='s3+http://BACKUP-BUCKET/backups'
export AWS_ACCESS_KEY_ID=IAM_ACCESS_KEY
export AWS_SECRET_ACCESS_KEY=IAM_SECRET_KEY
</pre>
		<li>Change these values to include the bucket name, IAM Access Key, and IAM Secret key created in Step 1 - Create a New IAM User and Step 2 - Create a New S3 Bucket.</li>
		<li>Once you've made your changes, exit insert mode and save your changes</li>
	</ol>
</ol>

<h2>Step 4 - Take a Backup</h2>
<ol>
	<li>Refer to the "SSH Into an EC2 Server" on the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Common-Tasks-&-Commands">Common Tasks & Commands</a> page for instructions on connecting to the server through an SSH client</li>
	<li>Once connected, assume admin rights by running "sudo bash"</li>
	<li>Run the backup command by typing the following:</li>
<pre>
/root/backup.sh
</pre>
	<li>You will then see confirmation that a backup has occurred</li>
	<li>You can double check that a backup has occurred by checking the S3 bucket you created in Step 2 - Create a New S3 Bucket</li>
</ol>