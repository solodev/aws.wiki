Restoring up your Solodev CMS Enterprise Opsworks involves logging in via SSH to the EC2 <strong>control</strong> server and running the restore script itself. The restore pulls an image from a designated S3 bucket that is created upon software installation, using IAM user credentials also created at the time of installation. Before beginning this process, please take note of these prerequisites:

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
	<li>Refer to the "SSH Into an EC2 Server" on the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Common-Tasks-&-Commands">Common Tasks & Commands</a> page for instructions on connecting to the <strong>control</strong> server through an SSH client</li>
	<li>Once connected, assume admin rights by running "sudo bash"</li>
	<li>Run the restore command by typing the following:</li>
<pre>
/root/restore.sh
</pre>
	<li>This will restore the latest set of backup files within the designated S3 bucket.</li>
</ol>

<h2>(Optional) Modify Restore Script Prior to Running</h2>
You may need to modify the script to restore from a different S3 bucket. This is particularly the case when launching new stacks and you want to mount your existing client files into the new environment.
<ol>
	<li>Refer to the "SSH Into an EC2 Server" on the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Common-Tasks-&-Commands">Common Tasks & Commands</a> page for instructions on connecting to the <strong>control</strong> server through an SSH client
	<li>Once connected, assume admin rights by running "sudo bash"</li>
	<li>Edit the primary restore script located at "/root/restore.sh" (refer to the "Editing Files on the Server with Vi" on the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Common-Tasks-&-Commands">Common Tasks & Commands</a> page for instructions on how to edit with a SSH client)</li>
</ol>