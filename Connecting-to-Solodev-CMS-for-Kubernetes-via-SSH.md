## Overview

The Kubernetes dashboard allows users to ssh into an instance of Solodev CMS for Kubernetes. Accessing Solodev CMS via SSH involves connecting to the Kubernetes Dashboard and locating the instance name for port 80. Please refer to Section 8: Connect to Kubernetes Dashboard on the [Launch Solodev Kubernetes for EKS](https://github.com/techcto/quickstart-solodev-eks/blob/master/pages/deploy-solodev-eks.md) page for more information. 

## Prerequisites 
To connect to an instance of Solodev CMS via SSH users should:

1. Configure a [VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) and [EC2 Key Pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) that will be used to install the EKS cluster.
1. [Install and configure an EKS cluster.](https://github.com/techcto/quickstart-solodev-eks/blob/master/pages/deploy-solodev-eks.md)
1. [Deploy Solodev CMS on an EKS Cluster via CloudFormation](https://github.com/techcto/quickstart-solodev-eks/blob/master/pages/deploy-solodev-cms.md). 


## Connecting Solodev CMS via SSH

To connect to Solodev CMS via SSH: 

1. Connect and login to the Solodev Dashboard
1. Click the select box under Namespace.
1. Choose solodev-dcx.
1. In the Kubernetes dashboard, click Pods. 
1. Click the instance name for port 80. 
1. Click the Terminal icon located in the top right-hand corner of the screen.
1. Once connected the user can assume super admin rights by running sudo bash. 
1. Users can exit bash by typing “exit” and pressing enter. 




