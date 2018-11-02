Restoring up your Solodev CMS Pro involves logging in via SSH to the EC2 server and running the restore script itself. The restore pulls an image from a designated S3 bucket that is created upon software installation, using IAM user credentials also created at the time of installation. Before beginning this process, please take note of these prerequisites:

<h2>Prerequisites</h2>
<ul>
	<li>EC2 Key Pair</li>
	<ul>
		<li>In order to SSH into the server</li>
		<li>This should be the same Key Pair selected when originally installing the software</li>
	</ul>
</ul>

<h2>Step 1 - Run Restore Script</h2>
<ol>
	<li>Refer to the "SSH Into an EC2 Server" on the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Common-Tasks-&-Commands">Common Tasks & Commands</a> page for instructions on connecting to the server through an SSH client</li>
	<li>Once connected, assume admin rights by running "sudo bash"</li>
	<li>Run the restore command by typing the following:</li>
<pre>
/root/restore.sh
</pre>
	<li>Your restore files should now be mounted in your environment</li>
</ol>