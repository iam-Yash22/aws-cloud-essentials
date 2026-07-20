# Build a Virtual Private Cloud


**Author:** yashshinde22122005@gmail.com  
**Email:** yashshinde22122005@gmail.com

---

## Build a Virtual Private Cloud (VPC)

![Create VPC](images/Build_a_vpc.png)

---

## Introducing Today's Project!

In this project, I will demonstrate setting up a Viirtual Private Connection on Amazon AWS . 
I'm doing this project to learn fundamentals of cloud computing and cloud network infrastructure . It is essential for one to be able to setup their own VPC in order before getting deep into Cloud computing .

### What is Amazon VPC?

Amazon VPC is Amazon Virtual Private Cloud which is basically an individual environment private to client to be able to deploy their own network infrastructure on AWS cloud . and it is useful because it helps in isolating one's thier own Network infrastructure with respect to the VPCs of other users despite being hosted on same hardware . It also enables efficient and a well-measured and provisioned allotment of network resources to individuals so that , they can utilize their cloud resources without any need of extra requirements related to resource isolation and environment protection .

In today's project, I used Amazon VPC to deploy private and Public Subnets and then , connect Public subnet with Internet Gateway experimenting the Subnet to connect to  public network connections . I understood deployment of Internet Gateways , Subnets and even VPCs , while i also learned that the other resources depend upon VPCs .

### Personal reflection

This project took me four hours of time to complete . and was actually covered in an enjoyed and interesting to learn environment .

One thing I didn't expect in this project was introduction to Amazon AWS CLI . it was good learning few commands using AWS CLI , and learning how to handle , and perform operations on different cloud components . The commands are easy to learn and resemble similarity to normal communication language and also are swift for execution . 

---

## Virtual Private Clouds (VPCs)

### What I did in this step

In this step, I will access the VPC console on my AWS account because , i want to create my own VPC .


### How VPCs work

VPCs are similar to those of small private cities inside a whole world of AWS . It's basically owning your own private networking resources allocated for your own private space . This helps in utilizing the network services by each individual client without interfering with resources allocated to other clients , resulting in maintaining of isolation of the resources allocated for individual user.

### Why there is a default VPC in AWS accounts

There was already a default VPC in my account ever since my AWS account was created. This is because the user should be able to launch different instances immediately without need of learnign of how to set up VPC or if there's necessity of immediate deployment of an instance immediately after creating account . This is easy for users who are new to AWS and they first learn launching instances like Amazon EC2 instance .

![Create VPC](images/Build_a_vpc.png)

### Defining IPv4 CIDR blocks

To set up my VPC, I had to define an IPv4 CIDR block, which is 10.0.0.0/16 . Which literally means that the first two octets of my IP address are fixed . Mainly , CIDR block helps in identifying and distinguishing between the network block and host block of a distinct IP address allocated . In this case , the IP address contains first two octets reserved for the identification of the network part while the last two blocks help in establishing the host part . By default it means that the IP address has equally divided dedicated octets for both the Network and Host part of the IP address . It is important to know that the digit written after the IP address address along with a "/" represents the CIDR digit which distinguishes between the network and the host part .

---

## Subnets

### What I did in this step

In this step, I will... launch a subnet in my VPC because , VPCs require subnetting in order to isolate the dataflow and different instances initiated and working using different sets of assigned subnet blocks of the designated IP to the VPC . 

### Creating and configuring subnets

Subnets are like different neighborhoods inside my city (VPC). We use subnets to group resources with similar access rules and restrictions. Some subnets might be public areas that all resources can access (public subnets) while others are private areas with limited access (private subnets). There are already subnets existing in my account, one for every Availability zone in order for the backup for failure of any service . 

### Public vs private subnets

The difference between public and private subnets are that the private subnets aren't exposed to the internet and can contain instances that save sensitive data or the data that's not supposed to be opensourced for public .  For a subnet to be considered public, it has to be connected to an Internet Gateway . It's important for a subnet to be connected to an internet gateway for having connection with the internet . Like an instance which is hosting a public website , needs internet gateway in order to be publically available for people to connect it . 

![Create VPC](images/private-public_subnets.png)

### Auto-assigning public IPv4 addresses

Once I created my subnet, I enabled auto assign IPV4 addresses , This setting makes sure that the subnet is allocated a public IPV4 address so that the instances that are supposed to be launched under this subnet should be easily able to connect to the internet and should be publicly approachable when connected via internet gateway.

---

## Internet gateways

### What I did in this step

In this step, I will connect my VPC to internet because , the public subnet created inside the VPC needs a gateway in order to communicate with Internet traffic . 

### Setting up internet gateways

An internet gateway connects our city (VPC) and the outside world (internet). Internet gateways are key to making applications available on the internet. By attaching an internet gateway , our instances can access the internet and be accessible to external users. 
Every network usually needs an Internet Gateway in order to be able to communicate easily with Internet but in AWS , an Internet Gateway (IGW) does not have its own public IP pool. Instead, it acts as a pass-through that maps a resource's assigned Public/Elastic IP onto the network packet for one-to-one Network Address Translation (NAT). The Internet Gateway does not encapsulate the packet a second time. Instead, it performs a 1:1 replacement (Network Address Translation or NAT) on the existing IP header.

Attaching an internet gateway to a VPC means the VPC is now ready for communicating with the Internet and the deplyed public subnet can now access the internet and establish the communication with the internet outside ,  If I missed this step , then i won't be able to connect my public subnet to the external internet and , this would be a problem in establishing communication of the deployed instances with the outside world if required . 

![Create VPC](images/Internet_Gateway.png)

---

## Using the AWS CLI

### What I'm doing in this extension

In this project extension, I will be using Amamzon AWS cloudshell to run commands and use AWS CLI commands to set up a VPC , subnet and internet gateway . Because , having grip on commandline and AWS CLI commands are fast and quick in order to execute and handle . 

### Exploring CloudShell and CLI

VPC resources could also be created with CloudShell, which is the on-cloud AWS Command Line Interface (CLI) service offered by AWS where , CLI is the Command Line tool which comes in handy for engineer to handle the tasks and manipulate the cloud workflow using AWS commands , it's helpful in quickly executing tasks without any need of jumping page-to-page and using GUI for deploying cloud environment . Where the AWS CLI Excels ? :- 
1. Quick Data Querying and FilteringThe CLI is the fastest way to find specific information across your AWS account without clicking through dozens of console pages. It includes a powerful filtering engine (--query).
2. Managing Data and FilesThe CLI makes moving large amounts of data into or out of AWS incredibly simple, especially when interacting with Amazon S3.
3. Daily Operational Automation (Cron Jobs)Companies use the CLI in small cron jobs or automated scripts to handle repetitive, run-time tasks that happen after the network is built,etc many more.

### Debugging my setup

To set up a VPC or a subnet, you can use the command  
aws ec2 create-vpc --cidr-block 10.0.0.0/24 --query Vpc.VpcId --output text
. Make sure to avoid errors by including :- 1. Whitespaces across the parameters in command . 
2. CIDR IP block format , and must be lying inside the range of the designated VPC IP block .
3. Range of CIDR block , and also the successful creation of VPC .

![Create VPC](images/aws_cli.png)

### Comparing CloudShell vs AWS Console

Compared to using the AWS Console, an advantage of using commands is the commands are quick and swift to run and perform without migrating frequently to different tabs and search all the required resources and deploy one by one , using Console is definitely a bit of time consuming than that of using CLI . An advantage of using the Console is that it cannot be easily verified that whether the resources got created or not or whether any command was simply run over multiple times resulting creating unnecessary deployed services . It is kind of sure that despite the swiftness of AWS CLI , one has to still verify the infrastructure deployment on their own using console and there are still various other commands to know yet . Overall, I preferred a mix combination of both to be used for the best of their benifits they offer cuz both are helpful in their own manner. 

---

---
