## Step 1: Subscribe on the AWS Marketplace

Solodev is a professionally managed, enterprise-class Content Management System (CMS). Before launching one of our products, you'll first need to subscribe to Solodev on the <a href="https://aws.amazon.com/marketplace/pp/B01LXZKO21?qid=1534773581495&sr=0-1&ref_=srh_res_product_title">AWS Marketplace.</a> Click the button below to get started: 
<table>
	<tr>
		<td width="60%"><a href="https://aws.amazon.com/marketplace/pp/B01LXZKO21?qid=1534773581495&sr=0-1&ref_=srh_res_product_title"><img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/AWS_Marketplace_Logo.jpg" /></a></td>
		<td><a href="https://aws.amazon.com/marketplace/pp/B01LXZKO21?qid=1534773581495&sr=0-1&ref_=srh_res_product_title"><img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/Subscribe_Large.jpg" /></a></td>
	</tr>
</table>

<strong>Already have a Solodev license? Call <a href="tel:1.800.859.7656">1-800-859-7656</a> and we’ll activate your subscription for you.</strong>

## Step 2: Return to the Solodev CMS Pro Product Page

Once you complete your subscription in the AWS Marketplace, simply return to the <a href="https://github.com/solodev/AWS-Launch-Pad/blob/master/pages/solodev-cms-pro.md">Solodev CMS - Professional Edition product page</a>.<br/><br />

## Step 3: Configure Your VPC and EC2 Key Pair

Please note that both a <a href="http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Introduction.html">VPC</a> and <a href="http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html">EC2 Key Pair</a> must be configured within the region you intend to launch your stack. If the following items are already created, you can skip directly to launch.<br/><br />

## Step 4: Launch your CloudFormation Stack

Once you’ve configured your <a href="http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Introduction.html">VPC</a> and <a href="http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html">EC2 Key Pair</a>, you can launch your CloudFormation stack. Select the AWS region of your choice on the <a href="https://github.com/solodev/AWS-Launch-Pad/blob/master/pages/solodev-cms-pro.md">Solodev CMS - Professional Edition product page</a>.<br/><br/>

## Step 5: Fill Out the CloudFormation Stack Wizard

Clicking on the "Launch Stack" button will redirect you to the the Create Stack wizard.

<strong>Select Template</strong><br/>
Select the template used to create the stack. The "solodev-pro-single.yaml" template should be preselected. Click "Next" to continue.

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/install/template-solodev-cms-pro.jpg" /> 

<strong>Specify Details</strong><br/>
Configure your stack name (set to "solodev-cms" by default) and the various stack parameters. For a full description of these parameters, visit the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Install-Parameters">Install Parameters</a> page.

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/install/parameters-solodev-cms-pro.jpg" />

<strong>Options</strong><br/>
Configure the stack options. In most instances, the default options are recommended and you can click "Next" to continue. For a full description of these options, visit the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Install-Options">Install Options</a> page.

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/install/options-solodev-cms-pro.jpg" />

<strong>Review</strong><br/>
With everything configured, review your details and options. Ensure that the "I acknowledge that AWS CloudFormation might create IAM resources with custom names" checkbox is selected and click on the "Create" button to launch your stack.

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/install/review-solodev-cms-pro.jpg" />

## Step 6: Monitor the CloudFormation Stack Creation Process

Upon launching your CloudFormation stack, you will be able to monitor the installation logs under the "Events" tab. The CloudFormation template will launch several stacks related to your Solodev instance including EFS, EDS, and EC2. If you encounter any failures during this time, please visit the <a href="https://github.com/solodev/AWS-Launch-Pad/wiki/Common-Issues">Common Issues</a> page to begin troubleshooting.

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/install/monitor-solodev-cms-pro.jpg" />

## Step 7: View CloudFormation Stack Outputs

If your stack builds successfully, you will see the green "CREATE_COMPLETE" message. Click on the primary stack and view the "Outputs" tab. You will find the IP address associated with the Solodev backend.

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/install/outputs-solodev-cms-pro.jpg" />

## Step 7: Login to Solodev

Visit the IP address acquired in Step 7. Login to CMS using the username "Solodev" and the password you configured in Step 5.

<img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/install/login-solodev-cms-pro.jpg" />