# VPC Traffic Flow and Security

**Author:** yashshinde22122005@gmail.com  
**Email:** yashshinde22122005@gmail.com

---

## VPC Traffic Flow and Security

![Image](images/new-security-grp.)

---

## Introducing Today's Project!

### What is Amazon VPC?

An Amazon Virtual Private Cloud (VPC) is a secure, isolated private network that you launch inside the Amazon Web Services (AWS) cloud. and it is useful because
 Enhanced Security: It lets you isolate sensitive infrastructure (like user databases) in private subnets with no internet access, while placing public web servers in separate, public-facing subnets.Granular Network Control: You have total control over the network architecture, including choosing your own IP address ranges, creating subnets, and configuring route tables and gateways.Advanced Traffic Filtering: It integrates directly with Security Groups (instance-level firewalls) and Network ACLs (subnet-level firewalls) to block unauthorized network access [AWS SG].Hybrid Cloud Connectivity: You can securely connect your on-premises corporate office or physical data center directly to your AWS VPC using a Virtual Private Network (VPN) or AWS Direct Connect.Cost-Effective Scalability: It eliminates the massive upfront cost .

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to find and locate all of the possible VPCs across all of my account's possible regions , this was done with help of EC2 global view.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was , the ease of locating all of the VPCs , without much effort of checking into GUI

### This project took me...

This project took me 30 minutes in order to complete.

---

## Route tables

Route tables are tables which are used in order to direct the data traffic flow of a designated VPC , and manage the incoming and outgoing data traffic and routes which lie under the assigned CIDR configurations . Route tables route the data based on the (Most restrictive CIDR IP ) which is often supposed to be the Closest CIDR address expected by the data packet . If not , then the traffic is diverted by the route table either to other routes considering the routing rule or else , the data is directed back to the internet outside by route table .

Routes tables are needed to make a subnet public because , :- The route table decide the outbound rule deciding all the designated outbound traffic goes outside of the VPC into the Internet Gateway , as the traffic is designatedly sent to the outbound traffic route of 0.0.0.0/0 route. Also , The VPC router uses a standard networking principle called Longest Prefix Match.When traffic enters the VPC, the router evaluates all matching rules and selects the most specific (most restrictive) destination CIDR block first. It only falls back to broader rules if a specific one does not exist.

![Image](images/new_route.png)

---

## Route destination and target

Routes are defined by their destination and target, which mean , the routes are declared in order to carry the data which they are supposed to based on these two designations. The route table cannot identify whether the data is inbound or outbound and where should the data go , also it helps in order to the route table to analyze that from where the data is supposed to be gone in order to travel across this route . Like for example , there are two routes one in which the Data specified to be transported to the internet will have the source IP of the deployed resource while the [Destination] address will refer to 0.0.0.0/0 , the [Target] however will decide through what will data go like in this case , it's "IGW" . It is basically the decision taken to understand that through Internet Gateway or VPC peer wher the data travels.

The route in my route table that directed internet-bound traffic to my internet gateway had a destination of 0.0.0.0/0 which is supposed to represent the destination of the data to be sent through the route and the data is meant to be sent to Internet . while the Target is set to the public Internet Gateway ID , intending to direct the traffic flow to follow the path through the designated Internet Gateway.

![Image](images/new_route.png)

---

## Security groups

A security group is a fundamental concept in cloud computing and network security that acts as a virtual firewall. It controls the incoming (inbound) and outgoing (outbound) traffic allowed to reach or leave associated resources, such as virtual servers or databases, ensuring unauthorized access is prevented

### Inbound vs Outbound rules

Inbound rules are a security setting that determines what incoming network traffic is allowed to reach your server or resource. By default, most firewalls and security groups block all incoming traffic , we need to create inbound rules to open specific doors for legitimate traffic I  configured an inbound rule that let's the open Internet traffic for HTTP packets to be diverted into my VPC , by allowing source traffic to be from the IP 0.0.0.0/0 .

An outbound rule is a security setting that determines what network traffic is allowed to leave your server or resource to go out to the internet or other parts of your network.While inbound rules control who can come in, outbound rules control where your server is allowed to talk to. In most cloud platforms (like AWS), security groups automatically come with a default outbound rule that allows all traffic to leave.  By default, my security group's outbound rule is set with the destination IP block to be 0.0.0.0/0 , which indicates that the data set to be outbound is supposed to be sent on Internet . 

![Image](images/new_route.png)

---

## Network ACLs

 A Network Access Control List (NACL) is a layer of security for your cloud network that acts as a firewall for controlling traffic in and out of an entire subnet.
Key Characteristics of a Network ACLSubnet-level control: It applies to all resources within an entire subnet, rather than individual virtual machines.Stateless filtering: It does not remember traffic. If you allow inbound traffic on a port, you must explicitly create an outbound rule to allow the response traffic to leave.Allow and Deny rules: Unlike security groups (which only support "allow" rules), Network ACLs let you explicitly deny specific traffic (e.g., blocking a specific malicious IP address).Numbered rule evaluation: Rules are processed in order, starting with the lowest number. The moment a rule matches the traffic, it is applied, and any higher-numbered rules are ignored.

### Security groups vs. network ACLs

The difference between a security group and a network ACL is that :- Key differences of Security GroupsInstance-Level: Protects individual resources like virtual machines.Stateful: Automatically allows return traffic for approved requests.Allow-Only: Supports rules to permit traffic, never explicit blocks.All-or-Nothing: Evaluates all rules simultaneously before granting access.Default Block: Denies all inbound traffic by default until you add rules.Key Differences of Network ACLs (NACLs)Subnet-Level: Protects all resources inside an entire network zone.Stateless: Requires separate, explicit rules for both incoming and outgoing traffic.Allow & Deny: Supports rules to both permit and explicitly block traffic.Numbered Order: Evaluates rules sequentially by number (lowest number wins).Default Pass/Block: Cloud defaults usually allow everything until you customize them.

---

## Default vs Custom Network ACLs

### Similar to security groups, network ACLs use inbound and outbound rules

The universal rule for all default Network ACLs (NACLs) is Rule 100, which explicitly allows all traffic to enter and leave the subnet.Every default NACL contains exactly four rules: two for inbound traffic and two for outbound traffic. They are structured as follows:
The Default Inbound RulesRule 100: Allows all traffic from any source (0.0.0.0/0) on all ports and protocols.Rule *: The permanent system fallback rule that denies all traffic.Because the system evaluates rules in numerical order, Rule 100 matches everything first, meaning the asterisk (*) deny rule is never reached. 
The Default Outbound RulesRule 100: Allows all traffic to leave for any destination (0.0.0.0/0) on all ports and protocols.Rule *: The permanent system fallback rule that denies all traffic.

When you create a custom Network ACL, its default behavior is the exact opposite of a default NACL: it starts completely blank and denies 100% of all inbound and outbound traffic

![Image](images/inbound_NACL.png)

---

## Tracking VPC Resources

I created additional VPC , internet Gateway and a Security group Instead of my usual region, I used ap-south-1 .
Teams would use multiple regions to Improve latency for their end users, which means apps run faster because resources are physically closer to the users' location.
Protect themselves from natural disasters and other risks - if one Region experiences an outage, other Regions can maintain operations.

AWS EC2 Global View is a centralized, read-only dashboard that allows you to monitor and search your core EC2 and network resources across all AWS Regions simultaneously. It solves the problem of having to click through regions one by one to find where an instance, VPC, or security group is hidden . I could even narrow down my search by selecting the name of region and then filtering the search based on the type of resource deployed .Without EC2 Global View, i would have to manually change each region , where i have or previously had deployed resources one by one which could have made task pretty difficult in itself .

Now that I've learnt about EC2 Global View, I'd use it again to check and monitor deployed resources across every accessible region possible under my privilege whenever it is supposed to check the type of resources that are deployed differently across multiple regions .

![Image](images/Ec2-global-view.png)

---

---
