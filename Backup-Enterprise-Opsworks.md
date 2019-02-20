Backing up your Solodev CMS Enterprise Opsworks involves logging in via SSH to the EC2 <strong>control</strong> server and running the backup script itself. The backup saves an image to a designated S3 bucket that is created upon software installation, using IAM user credentials also created at the time of installation. Before beginning this process, please take note of these prerequisites:

<h2>Prerequisites</h2>
<ul>
	<li>EC2 Key Pair</li>
	<ul>
		<li>In order to SSH into the server</li>
		<li>This should be the same Key Pair selected when originally installing the software</li>
	</ul>
</ul>

<h2>Step 1 - Take a Backup</h2>
<ol>
	<li>Refer to the "SSH Into an EC2 Server" on the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Common-Tasks-&-Commands">Common Tasks & Commands</a> page for instructions on connecting to the <strong>control</strong> server through an SSH client</li>
	<li>Once connected, assume admin rights by running "sudo bash"</li>
	<li>Run the backup command by typing the following:</li>
<pre>
/root/backup.sh
</pre>
	<li>You will then see confirmation that a backup has occurred</li>
	<li>You can double check that a backup has occurred by checking the S3 bucket that was created at the time of software installation.</li>
</ol>