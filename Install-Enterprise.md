## Step 1: Subscribe on the AWS Marketplace

Solodev is a professionally managed, enterprise class Content Management System (CMS). Before launching Solodev Enterprise CMS, users first need to subscribe to Solodev on the AWS Marketplace. Click the button below to get started. 

<table>
	<tr>
		<td width="60%"><a href="https://aws.amazon.com/marketplace/pp/B07KMH1HLG?qid=1585770385657&sr=0-4&ref_=srh_res_product_title"><img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/AWS_Marketplace_Logo.jpg" /></a></td>
		<td><a href="https://aws.amazon.com/marketplace/pp/B01LXZKO21?qid=1534773581495&sr=0-1&ref_=srh_res_product_title"><img src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/Subscribe_Large.jpg" /></a></td>
	</tr>
</table>

**Already have a Solodev license? Call 1-800-859-7656 and we’ll activate your subscription for you.**

## Step 2: Return to the Solodev CMS Enterprise Product Page

Once subscribed, return to the [Solodev CMS Enterprise Edition product page](https://github.com/solodev/aws/blob/master/pages/solodev-cms-enterprise-opsworks.md).

## Step 3: Configure VPC and EC2 Key Pair

Please note that both a [VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) and [EC2 Key Pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) must be configured within the region the user intends to launch their stack. If these items are created, please skip directly to launch. 

## Step 4: Launch your CloudFormation Stack

Once the VPC and EC2 Key Pair are configured, users can launch their CloudFormation stack. Select the AWS region of choice on the [Solodev CMS – Enterprise Edition product page](https://github.com/solodev/aws/blob/master/pages/solodev-cms-enterprise-opsworks.md).

## Step 5: Populate the CloudFormation Stack Wizard

Clicking on the **Launch Stack** button redirects the user to the Create Stack wizard.
 
**Select Template**

Select the template used to create the stack. The **solodev-enterprise-opsworks.yaml** template should be pre-selected. Click Next to continue. 

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_1.jpg)



**Specify Details** 

Configure the stack name and the various stack parameters. For a full description of these parameters, visit the [Install Parameters](https://github.com/solodev/aws/wiki/Install-Parameters) page.

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_2.jpg)

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_3.jpg)

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_4.jpg)
 
**Options** 

Configure the stack options. In most instances, the default options are recommended. Click **Next** to continue. For a full description of these options, visit the Install Options page. 

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_5.jpg)

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_6.jpg)



**Review**

Once the stack is configured, review the details and options. Ensure that the **“I acknowledge that AWS CloudFormation might create IAM resources with custom names”** and **"I acknowledge that AWS CloudFormation might require the following capability: CAPABILITY_AUTO_EXPAND"** checkboxes are selected and click on the **Create** button to launch the stack.

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_7.jpg)

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_8.jpg)

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_9.jpg)

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_10.jpg)

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_11.jpg)

## Step 6: Monitor the CloudFormation Stack Creation Process

Upon launching the CloudFormation stack, the user is able to monitor the installation logs under the Events tab. The CloudFormation template will launch several stacks related to the Solodev instance including EFS, EDS, and EC2. If any failures are encountered at this time, please visit the Common Issues page to begin troubleshooting. 

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_12.jpg)

## Step 7 View CloudFormation Stack Outputs

When the stack builds successfully, the user is alerted with a green **CREATE_COMPLETE** message. Click on the primary stack and view the Outputs tab. The user will find the CNAME associated with the Solodev backend. 

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_13.jpg)

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_14.jpg)

## Step 8 Login to Solodev

Visit the CNAME acquired in Step 7. Login to CMS using the username solodev and the password configured in Step 5. 

![AWS_Stack](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/stack_wizard_ent_15.jpg)
