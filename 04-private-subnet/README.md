# Creating a Private Subnet



**Author:** yashshinde22122005@gmail.com  
**Email:** yashshinde22122005@gmail.com

---

## Creating a Private Subnet

![Image](images/subnet_config.png)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon Virtual Private Cloud (VPC) is a service that lets you launch AWS resources into a logically isolated virtual network that you define. It gives you complete control over your virtual networking environment, acting like a traditional data center network but with the scalability and flexibility of the AWS Cloud.
 It is useful because :- 1. Enhanced Security and Complete Traffic Isolation
2. Advanced, Granular Traffic Controls
3. Seamless Hybrid Cloud Connectivity
4. High Performance and Scalability
5. Private Service Integration


### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to host my private subnet which can communicate with only subnets inside my VPC , it acted as a boundary of the scope of communication that is permissible to the created private subnet allowing it to establish a well maintained and managed connection .

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is that the New private subnet is automatically assigned to route table and NACL of the VPC itself . I was supposed to assign new Route Tables , NACL to it customizing it's priorities.

### This project took me...

This project took me 1hr to complete it totally.

---

## Private vs Public Subnets

The difference between public and private subnets is that : Public Subnets:-Internet Gateway , Connected directly to an Internet Gateway (IGW).Public IPs have Resources receive public IP addresses.Bi-directional , Accessible from the public internet.External Facing, Hosts user-facing systems.
Private Subnets:-Isolated Network , Hidden completely from the public internet.NAT Gateway , Uses NAT gateways for outbound updates.No Inbound: Blocks unsolicited inbound traffic.Data Security , Protects sensitive backend infrastructure

Having private subnets are useful because:- 
No Public Exposure: Resources lack public IP addresses. Hackers on the internet cannot scan or target them directly.Blast Radius Reduction: Compromising a public web server does not automatically grant a hacker access to database layers.Human Error Protection: If an engineer accidentally sets a firewall rule to "allow all traffic," a private subnet still blocks internet entry.Compliance Safeguards: Meets strict regulatory standards (like PCI-DSS or HIPAA) that explicitly forbid storing sensitive data on public networks.One-Way Internet Communication: Internal apps can pull security patches or connect to payment APIs via a NAT Gateway, but no external entity can initiate contact.Traffic Control: Forces all incoming application traffic to filter through a secure, inspected bottleneck like an Application Load Balancer.

My private and public subnets cannot have the same 
1. CIDR blocks :- No any subnet can overlap with the CIDR block that is allocated to other subnet . There cannot be shared usage of IPs between both CIDR blocks .
2. The Same Route TableThis is the most critical distinction.A public subnet must use a route table containing a route to an Internet Gateway (0.0.0.0/0 -> igw-xxxx).A private subnet must use a route table that blocks direct internet ingress. It either has no internet route or points its traffic to a NAT Gateway (0.0.0.0/0 -> nat-xxxx).
3. Network ACLs with Identical RulesWhile public and private subnets can technically be attached to the same Network Access Control List (NACL), doing so defeats their purpose.A public subnet NACL must allow inbound traffic from the public internet (ports 80/443).A private subnet NACL should strictly restrict inbound traffic to internal VPC components only.
4. Direct Internet Gateway Access :- A private ssubnet cannot be connected to Internet .

![Image](images/subnet_config.png)

---

## A dedicated route table

By default, my private subnet is associated with the a private subnet is implicitly associated with the main route table of your Virtual Private Cloud (VPC).

I had to set up a new route table because , the private subnet is supposed to be assigned a local route table that has the ip address of local subnets isolating it from the inbound and outbound Internet traffic 

My private subnet's dedicated route table only has one inbound and one outbound rule that allows only the local subnets as target that are situated in the same VPC to communicate with it , allowing a safe and manageable connection across both.

![Image](images/private_route_table.png)

---

## A new network ACL

By default, your private subnet is associated with the main route table and the default Network Access Control List (NACL) because AWS automatically applies a standard security and routing baseline to ensure your VPC functions immediately upon creation.

I set up a dedicated network ACL for my private subnet because private subnets require strict, fine-grained network boundaries that the default "allow-all" ACL cannot provide.

My new network ACL has two simple rules -
1. The Inbound RuleRule: Allow traffic only from your specific internal networks (like your public subnet or VPC CIDR).Why: This stops random outside traffic from reaching your private servers while allowing legitimate internal requests (like traffic from a load balancer)

2. The Outbound RuleRule: Allow traffic only to your specific destination (like your NAT Gateway or database peers) plus ephemeral ports (1024-65535).Why: NACLs are stateless. If you do not explicitly open outbound ephemeral ports, your servers cannot send back responses to approved inbound requests.

![Image](images/nacl-config.png)

---

---
