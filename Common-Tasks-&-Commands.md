<h2>SSH Into an EC2 Server</h2>
<p>You can SSH into any given EC2 server running Solodev through an SSH client (recommended: <a href="https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html">Putty</a>). You will need the Key Pair used at the time of the server's installation in order to connect.</p>

<ol>
	<li>Within your AWS account, navigate to the "EC2" dashboard</li>
	<li>Click on "Running Instances"</li>
	<li>Find the EC2 instances you want to connect to and note its IP address</li>
	<li>Using your SSH client, SSH into the server using the following credentials:</li>
	<ol>
		<li>Hostname: ec2-user@{{EC2 SERVER IP ADDRESS}}</li>
		<li>Password: (leave blank)</li>
		<li>SSH Authentication: PEM/PPK for the EC2 Key Pair specified during installation</li>
	</ol>
	<li>Once connected, you can assume super admin rights by running "sudo bash"</li>
	<li>You can exit bash by typing "exit" and hitting enter</li>
</ol>

<h2>Editing Files on the Server with vi</h2>
<p>You may need to edit certain files on the server, particularly when it comes to initially configuring your server for backup and restore. This includes modifying included files so that they use your unique AWS account related details. You can do this through your shell client using Vi text editor. A simple tutorial can be found below. You can find additional informaiton through a number of external resources such as by <a href="http://heather.cs.ucdavis.edu/~matloff/UnixAndC/Editors/ViIntro.html">Norm Matloff</a> and <a href="https://ryanstutorials.net/linuxtutorial/vi.php">Ryan Chadwick</a>.</p>

<ol>
	<li>Enter the file by running the following command:</li>
<pre>
vi FILENAME
</pre>
	<li>Enter "insert" mode by running the following command</li>
<pre>
i
</pre>
	<li>Find the lines that you need to edit and make your changes in your prompt:</li>
	<li>Once you've made your changes, exit insert mode by typing the following:</li>
<pre>
Esc
</pre>
	<li>Save your changes by typing the following and hitting enter:</li>
<pre>
:wq
</pre>
</ol>