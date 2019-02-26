Updating up your Solodev CMS Enterprise OpsWorks involves logging into the AWS account associated with your instance, navigations to OpsWorks, potentially updating the Chef cookbooks associated with the stack, changing the "CMSVersion" parameter to the updated version, and then finally redeploy the Solove app. 

<h2>Step 1 - Navigate to OpsWorks within AWS and select your Solodev stack</h2>

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/wiki/update-pro-stack.jpg" /> 

<h2>Step 2 - Update Chef cookbooks associated with the stack</h2>
<em>Note: Solodev will indicate whether the Chef cookbooks need to be updated with your notice of a pending update</em>
<ol>
	<li>From your stack dashboard, click on the "Run Command" button</li>
	<li>Ensure "Update Custom Cookbooks" is selected as the command</li>
	<li>Ensure the "Select all" checkbox is selected under "Instances"</li>
	<li>Click on the "Update Custom Cookbooks" button</li>
</ol>

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/wiki/update-pro-chef.jpg" /> 

<h2>Step 3 - Update the "CMSVersion" parameter in the Custom JSON of your Stack Settings</h2>
<ol>
	<li>From your stack dashboard, click on the "Stack Settings" button</li>
	<li>Click on the "Edit" button</li>
	<li>Modify the "CMSVersion" parameter in the Custom JSON so as to reference the new Solodev version number (Solodev will provide this with your notice of a pending update)</li>
	<li>Click on the "Save" button</li>
</ol>

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/wiki/update-pro-settings.jpg" /> 

<h2>Step 4 - Redeploy the Solodev app</h2>
<ol>
	<li>From your stack dashboard, click on "Deployments" in the left navigation</li>
	<li>Click on the "Deploy an App" button</li>
	<li>Ensure "Solodev (other)" is selected as the App</li>
	<li>Click on the "Deploy" button</li>
	<li>This will redeploy Solodev and get the CMSVersion number specified in Step 3</li>
	<li>You will see a checkmark next to the deployment indicating that the stack succesfully updated</li>
</ol>

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/wiki/update-pro-redeploy.jpg" /> 