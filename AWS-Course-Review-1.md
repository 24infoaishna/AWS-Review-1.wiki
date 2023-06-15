#S3 bucket management

-> Requirement 
*Cloud storage is required for project spreadsheet files
*Cloud files must be encrypted
*Cloud files should not be publicly accessible

->Solution
*Deploy S3 bucket
*Enable SSE
*Block all public access
*Upload sample files and test access

Note - Default encryption is none that can be modified by using encryption options.
- If the bucket is encrypted then the files that we upload in it are also encrypted.

#S3 Lifecycle management

->Requirement 
*Excel spreadsheet in the S3 projects 1892 bucket
*Achieve current file versions to Glacier after 1 year

->Solution

*Create S3 bucket lifecycle and transition rule

-From management we can add lifecycle rule
-Can be applied on a particular folder 
-Choose current version to archive  
-Choose time 
-Rule is created applies to whole bucket

#S3 Fault tolerance

->Requirement
*S3 bucket content must be available even during a regional outage 

->Solution

*Enable S3 bucket cross-region 

-Choose a project then in properties enable versioning 
-From management go to replication and add rule applicable for file or folder or we can create one.

#Appcomponent decoupling

->Reuirement

*Software developers in your organization are planning microservice decoupling
*The microservice will result in a large number of messages
*Messages sent between software components must be received even when a target software component is unavailable

->Solution
*Create a standard(not fifo) storage queue 

-Search SQS and create new standard queue ->get started on the basis of developer requirement
-We can see queue exist


#S3 VPC Creation

->Requirement
*An aws virtual network is needed for testing configuration changes to 2 line of business apps
*The network IPv4 IP address must fall within 192.167.0.0/16
*Each app's EC2 instances should run in an isolated netwrok

->Solution
*Create a VPC named VPC AppTesting using the 192.168.0.0/16 range
*Create an App1Subnet using the 192.168.1.0/24 range
*Create an App2Subnet using the 192.168.2.0/24

-Create VPC and two subnets tied to VPC 

#Securing VPCs withe a Network
































