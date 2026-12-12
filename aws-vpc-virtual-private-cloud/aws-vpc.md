
# AWS VPC- Virtual Private Cloud

This guide explains AWS Virtual Private Clouds (VPCs), IPv4/CIDR addressing, subnets, route tables, internet and NAT gateways, and VPC peering. Console-based exercises show how these components fit together in a training environment.

# Project Goals:

- Understand the fundamentals of virtual private cloud (vpc) and its components.

- Gain hands-on experience in setting up and configuring vpc, subnets, internet gateway, and vpc peering connections.

- Learn how to enable internet connectivity securely within a vpc. 

- Implement outbound internet access through the NAT gateway.

- Establish direct communication between VPCs using VPC peering.

**Learning Outcomes:**

- Acquired knowledge about vpc and its essential components, such as subnets,gateways,and route tables.

- Development skills in creating and configuring vpc resources using AWS management console.

- Learned how to set up routing tables to enable internet connectivity and outbound internet access securely.

- Explain VPC peering and its use in connecting non-overlapping VPC CIDR ranges.

- Enhanced understanding of network security principles and best practices for cloud environments.

# What is VPC, Subnets, Internet Gateway and NAT Gateway?

An AWS VPC is a logically isolated network in an AWS Region. Subnets divide its address range into smaller ranges within individual Availability Zones, and route tables determine where traffic is sent.

- An internet gateway can provide a route between a VPC and the internet for resources with public addressing and suitable security rules. It does not by itself make a subnet or instance secure.

- A NAT gateway lets resources in a private subnet initiate IPv4 connections to external services without accepting unsolicited inbound connections through that gateway. It performs address translation; it is not an anonymity service or a replacement for security groups, network ACLs, or patching.

- A router forwards packets between networks according to its routing table. The table maps destination prefixes to next-hop targets or interfaces, allowing the router to select where each packet should be sent.

# What is an IP address?

- An IP address identifies a network interface within an IP network and is used as the source or destination address in network communication. IPv4 addresses use 32 bits; IPv6 addresses use 128 bits.

- There are two main types of IP addresses: Public IP addresses and private IP addresses. However, each type has different versions, with IPv4 and IPv6 being the most common.

**Public IP address:** A globally routable address that can be reached over the internet when routes, firewall rules, and service configuration permit it. Public addressing alone does not grant access.


- A public IPv4 address is globally routable and is allocated by a provider or cloud platform. In AWS, an internet gateway route and suitable public addressing are also required for direct internet connectivity.

- It allows devices to communicate with other devices across the internet.

- Public IP addresses can be either dynamic or static. Dynamic IPs change periodically, often each time a device reconnects to the internet, while static IPs remain constant. Static IPs are typically used for servers, remote access, or services that require consistent connectivity.

**Private IP address:** An address used within a private network. Private IPv4 ranges are not routed across the public internet and can be reused in separate networks, provided connected networks do not have overlapping address ranges.

- Private IP addresses are typically assigned by a router or a DHCP (Dynamic Host Configuration Protocol) server within the network.

- Devices within the same private network communicate with each other using their private IP addresses.

- These addresses are not routable over the internet. They are used for internal network communication only and are hidden from the outside world.

- It is not globally unique and can be reused within different private networks without conflict.

IPv4 Address:

- IPv4 (Internet Protocol version 4) addresses are the most common type of IP addresses used today.

- They are 32-bit numeric addresses written in decimal format, separated by periods (e.g., 192.168.0.1).

- Modern IPv4 networks are planned with CIDR prefixes rather than the historical class A/B/C system. CIDR allows network sizes to be selected by prefix length.

- Each octet in an IPv4 address can have a value between 0 and 255. This is because each octet is made up of eight bits, and the maximum value that can be represented with eight bits is 255 (which is 11111111 in binary).

# IPv6 Address:

- IPv6 (Internet Protocol version 6) addresses are designed to replace IPv4 due to the exhaustion of available IPv4 addresses.

- IPv6 addresses are 128-bit hexadecimal addresses, represented in eight groups of four hexadecimal addresses, represented in eight groups of four hexadecimal digits separated by colons (e,g., 2001:0db8:85a3:0000:0000:8a2e:0370:7334).

- IPv6 addresses provide a much larger address space compared to IPv4, allowing for a virtually unlimited number of unique addresses.

# What is CIDR?

- CIDR notation represents a network as an address followed by a prefix length. For example, `192.168.1.0/24` contains 256 IPv4 addresses, from `192.168.1.0` through `192.168.1.255`. In AWS, five IPv4 addresses in each subnet are reserved by the platform. It's like having a shorthand for talking about big groups of addresses.

- For a conventional IPv4 subnet, the number of addresses is `2^(32 - prefix length)`. Usable host counts depend on the platform and subnet size; AWS reserves five IPv4 addresses in every subnet.

`2^(32 - CIDR notation) - 2`

The "-2" is for excluding the network address and the broadcast address.

**Example -**

Let's say we have a CIDR block of "192.168.1.0/24" Using the formula, I calculate:

`2^(32 - 24) - 2

=2^8 - 2

=256−2

=254`

# What is gateway?

A gateway connects networks or provides a specific network path. In AWS, an internet gateway connects a VPC to the internet, while a NAT gateway enables outbound IPv4 access from private subnets. Route tables direct traffic to the appropriate target.

Route tables use destinations and targets to direct traffic. In AWS, an internet gateway supports internet routing for a VPC, a NAT gateway supports outbound IPv4 connectivity from a private subnet, and a VPC peering connection routes traffic between non-overlapping VPC CIDR ranges.


# What is a Route table?

A route table is like a map that helps data find its way around a network. Just like a map shows the best route to get from one place to another, a route table tells devices on a network how to send data packets to their destinations.

- In simple terms, a route table lists different destinations and the paths ( or "routes") to reach them. When a devices receives data that it needs to send somewhere, it consults the route table to figure out where to send it.

- A route table maps destination CIDR blocks to targets such as a local route, internet gateway, NAT gateway, or peering connection. The most specific matching route is selected for each destination.

### Connection between Gateway and Route table.

Gateways:

- Gateways are devices (like routers of firewalls) that serve as entry and exit points between different networks

- They connect networks with different IP address ranges, such as my local network and the internet.

- Gateways receive incoming data packets and determine where the send them next based on routing information.

Route Tables:

- Route tables are tables maintained by networking devices (like routers or switches) that contain information about how to route data packets to their destinations.

- Each entry in a route table specifies a destination network and the next hop (gateway) to each that network.

- Devices consult the route table to determine the best path for forwarding data packets based on their destination IP addresses.


# Connection: 

- When a device (like computer or server) wants to send data to a destination outside of it's local network, it checks it's route table.

- The route table provides the information needed to determine the next hop (gateway) for reaching the destination network.

- The device then forwards the data packet to the specified gateway, which continues the process until the packet reaches its final destination.

In summary, gateways and route tables works together to facilitate the routing of network traffic between different networks. Gateways serve as the entry and exit points between networks, while route tables provide the necessary routing information to determine how data packets should be forwarded to their destinations.

Now let's come to the practical part,

# Steps -

1. Setting up a Virtual Private Cloud (VPC)

2. Configuring Subnets within the VPC

3. Creating Internet Gateway and attaching it to VPC

4. Enabling Internet Connectivity with the Internet Gateway by setting up Routing tables.

5. Enabling Outbound Internet Access through NAT Gateway

6. Estimating VPC peering Connections

# Part-1

1. Navigate to the search bar

a) Enter "VPC" Upon locating the relevant result, proceed to click on it, directing me to the Virtual Private Cloud (VPC) page.

![Screenshot showing the virtual private cloud](image/images/vpc-page.png)

2. Please navigate to the "Create VPC" option and click on it.

![Screenshot showing VPC creation form](image/images/create-vpc.png)

3. Please select the "VPC only" option, specify the IPv4 CIDR block, and proceed by clicking on the "Create VPC" button.

![Screenshot showing VPC-only network configuration](image/images/vpc-only.png)

**Note-** If you encounter an error message stating that the CIDR block size must be between "/16" and "/28" when creating a VPC, it indicates that your provided CIDR block falls outside of this recommended range. Adjusting the CIDR block to fall within the specified range should resolve the issue.

This is the VPC I have created.

![Screenshot showing the VPC after creation](image/images/vpc-created3c.png)

I am done with part 1 now, Let's move to part2 which is Configuring Subnets within the VPC,

**Part-2**

1. Navigate to the "Subnets" option lacated on the left sidebar.

a) Upon clicking, I will be directed to the "Subnets" page.

b) From there,proceed to click on the "Create subnet" button.

![Screenshot showing the creation of subnets](image/images/subnets.png)

2. Please, select the ID of the VPC that I have created in the previous step (part1)

![Screenshot showing the creation of vpc IP previous](image/images/vpc-ip-previous.png)

3. Now enter the subnet name, and specify the IPV4 CIDR for the subnet.

a) Choose the availability zone

b) And specify the IPV4 for the subnet.

c) To create another subnet, click on the "Add subnet" button

![Screenshot showing iPv4 CIDR block configuration for the subnet](image/images/subnet-name.png)

d) Repeat the same steps for the secound subnet

e) ensuring to specify the subnet name, choose the availability zone, and provide the IPV4 CIDR.

f) Once completed, click on the "Create" button to create the subnet.

To maintain consistency with our intention of creating both a public and a private subnet, ensure that the naming convention reflects this distincton appropriately.

![Screenshot showing iPv4 CIDR block configuration for the subnet](image/images/subnet-name2.png)


![AWS VPC internet connectivity diagram](image/images/aws-vpc-internet.png)

The following screenshot shows the public and private subnets created for this VPC.

![Screenshot showing the public private subnet created](image/images/public-private-subnet-created.png)

- With the creation of subnets, the second part of the task is now completed. Let's proceed to the next part, which involves creating on Internet Gateway and attaching it to VPC.

# Part-3

1. Navigate to the "Internet Gateway"option on the left sidebar.

a) Upon clicking, then, you will be directed to the Internet Gateway Page.

b) From there, proceed to click on the "Create Internet Gateway" button.

![Screenshot showing the creation of internet gateway](image/images/internet-geteways.png)

2. Specify the name of the Internet Gateway

a) proceed by clicking on the "Create Internet Gateway" button.

![Screenshot showing internet Gateway creation form](image/images/create-internet-gateway.png)

Now, the Internet gateway is been created successfully.


![Screenshot showing internet Gateway creation form](image/images/internet-gateway-created-successfully.png)


Now, you will notice that it is currently detached, indicating that it is not associated with any VPC. To enable internet connectivity, I have to attach the internet Gateway to the VPC I have previously created.


![Screenshot showing detached VPC Internet Gateway](image/images/internet-gateway-detached.png)


![Screenshot showing detached VPC Internet Gateway](image/images/internet-gateway-detached-vpc.png)

- Now, attach it to the VPC


![Screenshot showing the creation of attach vpc](image/images/attach-internet-gateway-igw.png)


![Screenshot showing the internet gateway attached](image/images/vpc-gateway-attached.png)


![The internet gateway diagram structure](image/images/aws-vpc-internate-gateway.png)


- Now, let's come to the next part which is Enabling Internet Connectivity with the Internet Gateway by setting up Routing tables.

# Part -4

1. Proceed to the "Route Tables" option located on the left sidebar.

a) Once there, click on the "Create route table" button

![Screenshot showing route table creation form](image/images/create-route-table.png)

2. Enter the name of the route table and select the VPC you previously created.

a) Finally, click on the "Create route table" button to proceed.

![Screenshot showing route table creation form](image/images/create-route-table2.png)


b) Next, click on Subnet associations, "followed by "Edit subnet associations" to associate the subnet with the route table, I will associate the public subnet with this route table. 

![Screenshot showing the "subnets association"](image/images/edit-subnet-association2.png)


3. Choose the public subnet and click on save association.

![Screenshot showing the public subnet association](image/images/edit-subnet-association.png)


4. Navigate to "Routes and then click on "Edit routes".

![Screenshot showing the edit-routes](image/images/edit-route-final1.png)


5. Click on add route.

![Screenshot showing VPC route table routes](image/images/add-routes.png)


6. Add a route with destination `0.0.0.0/0` and the internet gateway as its target. This route sends matching outbound traffic to the internet gateway; it does not by itself allow inbound access.

7. In the "Target" field, choose "Internet Gateway", and then select the Internet Gateway I have created. Finally, save the changes


![Screenshot showing the edit routes](image/images/edit-route2.png)


The route table has now been configured to route traffic to the Internet Gateway,allowing connectivity to the Internet. Sice only the subnet named "my-public-subnet-1" is associated with the route table, only resources within that subnet can access the internet.

![Screenshot showing the route table configured](image/images/routes-destination.png)



![The AWS vpc internet gateway diagram](image/images/routes-destination.png)


- Now, let's come to the next part which is Enabling Outbound Internet Access through NAT Gateway,(bt attaching NAT Gateway to the subnet and attaching the route table).

# Part-5

1. Navigate to the "NAT Gateways" section, then click on "Create NAT Gateway"


![Screenshot showing nAT Gateway creation form](image/images/NAT-gateway.png)

2. mention the name of the NAT Gateway.

![Screenshot showing nAT Gateway creation form](image/images/NAT-gateway.png)

3. Now, choose the private subnet

![Screenshot showing the NAT Gateway private subnet](image/images/NAT-gateway-private-subnet.jpg)

4. Now select the connectivity type as private.

![Screenshot showing the NAT Gateway private subnet connectivity"](image/images/nat-gateway-settings.png)


5. Then click on Create NAT Gateway.


![Screenshot showing nAT Gateway creation form](image/images/nat-gateway-settings1.png)


The screenshot below shows the NAT gateway after creation.

![Screenshot showing the creation of NAT Gateway successfully"](image/images/nat-gateway-successfully-created.png)

6. select the NAT Gateway.

7. Then navigate to the "Details" tab.

8. From there, locate the subnet ID and click on it.

![Screenshot showing the NAT Gateway subnet ID](image/images/nat-gateway-subnet-id.png)

9. In the subnet page, navigate to the "Route Table" section.

10. Then, click on the "route table ID" -In our case - 1"rtb-************

![Screenshot showing the route table ID](image/images/route-table-id-private-subnet.png)

11. Proceed to the "Routes" section, then click on "Edit routes"


![Screenshot showing the Routes "edit routes"](image/images/route-tables-edit-route.png)


12. Then click on "Add routes"


![Screenshot showing VPC route table routes](image/images/add-routes.png)

a) Select Destination as 0.0.0.0/0

b) In the "Target" field choose "NAT Gateway"

c) Then select the NAT Gateway already created.

d) Finally, save the changes.

![Screenshot showing the choose the NAT gateway save changes](image/images/choose-nat-gateway-save-changes.png)

Now, 13. On the subnet association section, click on edit subnet association.


![Screenshot showing the edit subnet association](image/images/edit-subnet-association2.png)

a) Choose the private subnet and click on "Save associations".


![Screenshot showing the private subnet and save changes](image/images/edit-subnet-save-association.png)

Now, the subnet has been successfully attached with the route table.

![Screenshot showing the subnet successfull attached with the route table](image/images/subnet-successfull-attached-to-route-table.png)


![The AWS vpc nat gateway internet](image/images/aws-nat-gateway-internet-diagram.png)


### Internet gateway and NAT gateway

An internet gateway is attached to a VPC. A subnet uses it for internet routing when its route table sends internet-bound traffic to the gateway and the workload has a public IPv4 address and suitable security rules. The gateway alone does not make an instance publicly reachable.

A NAT gateway is placed in a public subnet. A private subnet can route outbound IPv4 traffic through it to reach external services. The NAT gateway does not accept unsolicited inbound connections, but security groups and network ACLs still govern traffic.


![AWS VPC internet connectivity diagram](image/images/aws-vpc-internet-diagram.png)


Now, let's proceed further and come to our next part that involves Establishing VPC Peering Connections. For this let's first understand some terms-

**Note -** An Ec2 instances is a virtual server in AWS that anyone can use to run applications. It offers flexible computing power and can be easily scaled up or down. EC2 instances are widely used for hosting websites, running software, and processing data in the cloud.

# What is VPC Peering?

VPC peering is like connecting two virtual offices in the cloud so the can talk to each other directly. Just imagine two neighboring offices sharing files and chatting without going through a middleman.

- By default, EC2 instances in different VPCs cannot communicate with each other.

- To enable communication between EC2 instances in different VPCs, I can set up VPC peering, VPN connections, or AWS Direct Connect.

- VPC Peering establishes a direct network connection between the VPCs, allowing EC2 instances in one VPC to communicate with EC2 instances in the other VPC.


# Why do we need VPC Peering?

I need VPC Peering when I want different parts of my cloud network (VPCs) to work together smoothly. Maybe I have one VPC for my development team and another for the marketing team, and I want them to share data securely. That's where VPC peering comes in handy- it lets these VPCs communicate directly, making things easier for everyone.

Additionally, there are some key points that I should be aware of.

- Two VPCs cannot connect to each other. I need to set up VPC Peering or use a VPN or Direct Connect to establish connectivity.

- Subnets within the same VPC can communicate with each other by default. AWS sets up route tables to allow communication within the same VPC.

- EC2 instances in the same subnet can communicate with each other by default, assuming they have proper security group rules allowing the desired traffic.

- EC2 instances in different subnets within the same VPC can also communicate  with other by default, as long as their associated route tables are configured to allow traffic between subnets

## Now come to the practical part,

# Part-6

1. Let's begin by creating two VPCs in the same region
Alternatively, I may choose a different region if needed.


![Screenshot showing two VPCs created for the peering exercise](image/images/vpc-settings.png)

![Screenshot showing two VPCs created for the peering exercise](image/images/vpc-settings2.png)

2. Navigate to the "Peering Connections" option on the left sidebar.

a) Upon clicking, You will be directed to the VPC Peering Page.

b) From there, proceed to click on the "Create Peering Connection" button.


![Screenshot showing the creation of peering connection](image/images/create-peering-connection.png)


3. Now, provide a name for the VPC Peering connection.

a) select the requester VPC

b) Choose the account "My account" since the VPCs are in our own AWS account.

c) Ensure to use the same region, This Region (ap-southeast-1)," as the VPCs were created in the same region.

d) Next, select the accepter VPC

e) Proceed by clicking on the "Create Peering Connection" button.


![Screenshot showing the creation of peering connection](image/images/peering-connection-setting-accepter-requester.png)

Then you 'll see this,

![Screenshot showing the vpc peering](image/images/my-1st-vpc-peering.png)


4. In the peering Connection page, locate the "Actions" option on the right side.

a) Click on it, then select "Accept Request"


![Screenshot showing the vpc peering accept request](image/images/my-1st-vpc-peering2.png)


b) Click on Accept request.

![Screenshot showing the accept vpc peering request](image/images/accept-vpc-connection-peering-request.png)


5. Now, click on Main route table ID of the accepter VPC

![Screenshot showing the accepter vpc peering request](image/images/accepter-vpc.png)


6. Choose the route table.

a) then navigate to the "Routes" section

b) Click on "Edit route".


![Screenshot showing the Edit route](image/images/route-tables-edit-route.png)

c) Click on add route.

![Screenshot showing the add route](image/images/edit-route.png)

7. Go to the VPC page

a) select the requester VPC.

b) in the details tab, you'll find the IPV4 CIDR. (in this case-192.168.0.0./16)

c) Copy this CIDR and paste it in the "Destination" field when adding a route.


![Screenshot showing the CIDR IPv4 destination](image/images/ipv4-cidr-destination.png)

d) In the target, choose VPC Peering and then choose the peering connection I have created. Click on save changes.


![Screenshot showing the vpc peering, edit routes](image/images/edit-route-peering-connection.png)


8. Now, copy the IPV4 CIDR of the accepter VPC (in this case-172.16.0.0/16)

![Screenshot showing the CIDR IPv4 accepter VPC](image/images/ipv4-cidr-accepter-vpc.png)

9. Now, click on Main route table ID of the requester VPC.

![Screenshot showing the main route table ID of the requester VPC](image/images/main-route-table-id.png)


10. Choose the route table, then navigate to the "Routes" section Click on "Edit route"


![Screenshot showing the route table "edit route"](image/images/routes-section-edit-route.png)


11. Click on add route.

a) paste the CIDR in the "Destination" field.

b) In the target, choose VPC peering

c) Then choose the peering connection I have created.


The connection has been successfully established. Now, resources in the accepter VPC can connect to resources in the requester VPC, and vice versa.


![Screenshot showing the vpc1 and vpc2](image/images/vpc1-vpc2.png)

VPC Peering allows direct communication between two VPCs using private IP addresses. Region compatibility VPC peering can be set up between VPCs in the same AWS region or different regions and the same AWS account or different AWS accounts.

For more reference, then go through the [Create a VPC Peering connection](https://docs.aws.amazon.com/vpc/latest/peering/create-vpc-peering-connection.html#same-account-same-region)

**CIDR bLOCKS:** The CIDR blocks of the VPCs involves in the peering connection should not overlap or conflict with wach other. Each VPC must have a unique CIDR block.

**IP Addressing:** Resources in one VPC can communicate with resources in the peered VPC using their private IP addresses.


**Security Groups and NACLs:** Ensure proper configuration of security Groups and Network Access Control Lists (NACLs) to allow traffic between peered VPCs.


**Direct Communication:** Resources in one VPC can directly communicate with resources in the peered VPC without requiring internet access.


**Transitive Traffic:** Traffic cannot flow through a VPC peering connection to reach other VPCs not directly peered.


**Routing:** Update route tables in both VPCs to allow traffic to flow through the peering connection. Each VPCs route table must contain a route entry for the CIDR block of the peer VPC, pointing to the peering connection.

**Limitations:** There are limits on the number of VPC peering connections that can be established per VPC, as well as limitations on the number of route entries per route table.

Now, let's understand some more terms,

# What is a VPC endpoint?

A VPC endpoint connects a VPC to supported AWS services or endpoint services without requiring the same public internet route. For Amazon S3, a gateway endpoint adds routes to selected route tables. Access is still controlled by IAM policies, endpoint policies, bucket policies, and encryption settings.

Let's understand the problem I were facing,

When an EC2 instance accesses S3 without a VPC endpoint, its traffic follows the routes configured for that subnet; a private subnet may send it through a NAT gateway. An S3 gateway endpoint can route S3 traffic privately without requiring an internet gateway or NAT gateway.


![Screenshot showing the backing up data from EC2 to S3](image/images/problem-aws-cloud.png)


An S3 gateway endpoint keeps this service traffic on the AWS network path rather than routing it through the public internet. It does not replace TLS, IAM permissions, bucket policies, or other security controls; use those controls to protect data and restrict access.

![Screenshot showing the vpc endpoint to S3](image/images/vpc-endpoint.png)

**Project Reflection:**

- Successfully completed the project tasks related to setting up VPC infrastructure and configuring network components.

- Gained practical experience in navigating AWS management console and configuring VPC resources.

- Encountered challenges such as CIDR block size limitations and learned how to troubleshoot and resolve them effectively.

- Developed a deeper understanding of network architecture and cloud networking concepts through hands-on experimentation.

- Reviewed how route tables, security groups, network ACLs, NAT gateways, and VPC endpoints affect network access.

- Built foundational familiarity with AWS VPC design and console-based network configuration.

