## Overview
Users are able to easily update Solodev CMS Pro by logging into the AWS account associated with their instance, navigating to Opworks, updating the Chef cookbooks associated with the stack, changing the **CMSVersion** parameter to the updated version, and redeploying the Solodev application. 

## Step 1 -- Navigating to Opworks and selecting your Solodev stack

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent1.jpg)


![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent2.jpg)

## Step 2 -- Update Chef cookbooks associated with the stack

1. From the stack dashboard, click on the **Run Command** button.
1. Ensure **Update Custom Cookbooks** is selected under **Instances**.
1. Click on the **Update Custom Cookbooks** button.

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent3.jpg)

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent4.jpg)

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent5.jpg)

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent6.jpg)

## Step 3 -- Update the "CMSVersion" parameter in the Custom JSON of your Stack Settings

1. From your stack dashboard, click on the **Stack Settings** button. 
1. Click on the **Edit** Button.
1. Modify the **CMSVersion** parameter in the Custom JSON so as to reference the new Solodev version number (Solodev will provide this with your notice of a pending update).
1. Click on the **Save** button. 

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent7.jpg)

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent8.jpg)

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent9.jpg)

## Step 4 -- Redeploy the Solodev App 

1. From the stack dashboard, click on **Deployments** in the left navigation. 
1. Click on the **Deploy an App** button.
1. Ensure **Solodev (other)** is selected as the App.
1. Click on the **Deploy** button.
1. This will redeploy Solodev and get the CMSVersion number specified in Step 3. 
1. The user will see a checkmark next to the deployment indicating that the stack successfully updated.

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent10.jpg)

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent11.jpg)

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent12.jpg)

![AWS_upgrade_ent](https://raw.githubusercontent.com/solodev/aws/master/pages/images/wiki/upgrade_ent13.jpg)