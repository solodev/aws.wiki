## Overview
Public certificates allow administrators to deploy SSL sockets for use with their Enterprise Solodev Stack. Solodev recommends that administrator always request public certificates in AWS. This article shows the user how to request and validate a public certificate with presumption that the user’s domain name is hosted on AWS. 

## Prerequisites
Before requesting a certificate, users should secure a hosted domain name and create a hosted zone in AWS

## Step 1 – Requesting a certificate
* Login to AWS
* Open Certificate Manager
* Click Request a certificate
* Check the radio button beside Request a public certificate.
* Enter the Domain name in the text box. 
* Click Next. 
* On the Select validation method page, check the radio button for DNS validation. 
* Click Next.
* Accept the defaults on the Add Tags page.
* Click Review. 
* On the Review Page, click Confirm and request. 
* On the Validation page click Export DNS configuration to a file. 
* Open the .csv in Microsoft Excel or a similar spreadsheet program. 
* Add the records from the csv file to your DNS record table. 
 