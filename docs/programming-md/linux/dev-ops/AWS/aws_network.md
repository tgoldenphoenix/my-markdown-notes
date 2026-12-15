# AWS Networking & Security

Securing your system: IAM, security groups (filrewalls), and VPC (private network).

`NACLs` stands for Network Access Control Lists.

In AWS (and similar cloud platforms), a NACL is an optional layer of security that acts as a stateless firewall for controlling traffic entering and leaving one or more subnets.

Creating virtual networks allows you to build closed and secure network environments on AWS and to connect these networks with your home or corporate network.

- What are your responsibilities?
  * Configuring access management that restricts access to AWS resources like S3 and EC2 to a minimum, using AWS IAM
  * Configuring a firewall for your virtual network that controls incoming and outgoing traffic with security groups and NACLs

---

You can safely skip the Link Layer (Layer 2) for 99% of AWS work, Layer 3 (Network) and **Layer 4 (Transport)** are the two most important layers you configure in AWS.

- Layer 2 Data Link (MAC, Switches, VLANs): You never configure switches, VLAN tags, or MAC tables in a standard VPC.
- Layer 3 Network (IPs, CIDR, Routing): VPC CIDR blocks, Subnets, Route Tables, Internet Gateways, and NAT Gateways. Controls where packets go.
- Layer 4 Transport (TCP, UDP, Ports): Security Groups, Network ACLs (NACLs), Network Load Balancers (NLB), and SSH/SFTP (myscp). Controls which service/port is allowed to talk.
- Layer 7 Application (HTTP, DNS, TLS): Application Load Balancers (ALB), Route 53 (DNS), CloudFront, and API Gateway.

## Security Groups

Control incoming and outgoing traffic to your virtual machine, your database, or your load balancer with a **firewall**.  
For example, use a security group allowing incoming HTTP traffic from the internet to `port 80` of the load balancer. Or restrict network access to your database on port 3306 to the virtual machines running your web servers.

- It is a virtual firewall for your resources.
- firewall rules = security groups

A `security group` is a set of firewall rules that control the traffic to your instance. To connect through SSH from your local computer to your instance, you need a rule that allows SSH traffic from your local computer.

The IP address of your local computer might change over time if your internet service provider uses dynamic IP assignment. For test instances, it's okay to allow traffic from any IP address (0.0.0.0/0) so that you can always connect even if your IP address changes. However, for production instances, especially those with sensitive data, it's best practice to allow traffic only from known IP addresses.

## AWS Identity and Access Management (`IAM`)

The **Identity and Access Management (IAM) service** provides authentication and authorization for the AWS API.

When you send a request to the AWS API, IAM verifies your identity and checks whether you are allowed to perform the action. IAM controls _who_ (authentication) can do what (authorization) in your AWS account. For example, is the user allowed to launch a new virtual machine?

- The various components of IAM follow:
  * An `IAM user` is used to authenticate people or workloads running outside of AWS (cái này giống cái root account).
  * An `IAM group` is a collection of IAM users with the same permissions.
  * An `IAM role` is used to authenticate **AWS resources**, for example, an EC2 instance.
  * An `IAM identity policy` is used to **define** the permissions for a user, group, or role.

- **IAM Roles** authenticate AWS entities such as EC2 instances. Roles are attached to entities (EC2 instance, ECS container, Lambda function).
- **IAM users** authenticate the people who manage AWS resources, for example, system administrators, DevOps engineers, or software developers.

- IAM user & AWS account root user similarity:
  * Both have a password (needed to log in to the AWS Management Console)
  * Both Can have access keys (needed to send requests to the AWS API (e.g., for CLI or SDK)

By default, users and roles **can’t do anything**. You have to create an identity policy stating what actions they’re allowed to perform. IAM users and IAM roles use **identity policies** for authorization.

AMI (Amazon Machine Image). Khác với IAM.

An IAM role grants processes running on the EC2 virtual machine access to other AWS services. This is needed because you will use AWS services called Systems Manager and EC2 Instance Connect to establish an SSH connection with your virtual machine later.

### Defining permissions with an IAM identity policy

By attaching one or multiple **IAM identity policies** to an IAM user or role, you are granting permissions to manage AWS resources. Identity policies are defined in **JSON** and contain one or more **statements**. A statement can either allow or deny specific actions on specific resources. You can use the wildcard character `*` to create more generic statements.

---

**Identity vs. resource policies**

IAM policies come in two types. **Identity policies** are attached to users, groups, or roles. **Resource policies** are attached to resources. Very few resource types support resource policies. One common example is the S3 bucket policy attached to S3 buckets.

If a policy contains the property `Principal`, it is a resource policy. The Principal defines who is allowed to perform the action. Keep in mind that the principal can be set to `public`.

---

If you have multiple statements that apply to the same action, `Deny` overrides `Allow`. When you deny an action, you can’t allow that action with another statement.

Resources in AWS have an **Amazon Resource Name (ARN)**. Example of resource: an EC2 instance is a resource.  
The ARN of an EC2 instance: `arn:aws:ec2:us-east-1:878533158213:instance/i-3dd4f812`

The following two types of identity policies exist:

- `Managed policy`—If you want to create identity policies that can be **reused** in your account, a managed policy is what you’re looking for. There are two types of managed policies:
  1. `AWS managed policy`—An identity policy maintained by AWS. There are identity policies that grant admin rights, read-only rights, and so on.
  2. `Customer managed`—An identity policy maintained **by you**. It could be an identity policy that represents the roles in your organization, for example.
- `Inline policy`—An identity policy that **belongs** to a certain IAM role, user, or group. An inline identity policy **can’t** exist without the IAM role, user, or group that it belongs to.

### Users for authentication and groups to organize users

A user can authenticate using either a username and password or access keys. When you log in to the Management Console, you’re authenticating with your username and password. When you use the CLI from your computer, you use access keys to authenticate as the `mycli` user.

Groups can’t be used to authenticate, but they centralize authorization. So, if you want to stop your admin users from terminating EC2 instances, you need to change the identity policy only for the group instead of changing it for all admin users.

### Authenticating AWS resources with roles

**WARNING**: You should never copy a user’s access keys to an EC2 instance; use IAM roles instead! Don’t store security credentials in your source code. And never ever check them into your source code repository. Try to use IAM roles instead whenever possible, as described in the next section.

Various use cases exist where an EC2 instance needs to access or manage AWS resources. For example, an EC2 instance might need to do the following:

- Back up data to the object store S3
- Terminate itself after a job has been completed
- Change the configuration of the private network environment in the cloud

To be able to access the AWS API, an EC2 instance needs to authenticate itself. You could create an IAM user with access keys and store the access keys on an EC2 instance for authentication. But doing so is a hassle and violates security best practices, especially if you want to rotate the access keys regularly.

Instead of using an IAM user for authentication, you should use an IAM role whenever you need to **authenticate AWS resources** like EC2 instances. When using an IAM role, your access keys are injected into your EC2 instance automatically.

If an IAM role is attached to an EC2 instance, all identity policies attached to those roles are evaluated to determine whether the request is allowed.  
By default, no role is attached to an EC2 instance, and, therefore, the EC2 instance is not allowed to make any calls to the AWS API.

## Controlling network traffic to and from your virtual machine

You want traffic to enter or leave your EC2 instance only if it has to do so. With a firewall, you control ingoing (also called **inbound or ingress**) and outgoing (also called **outbound or egress**) traffic. 

If you run a web server, the only ports you need to open to the outside world are ports `80` for HTTP traffic and `443` for HTTPS traffic. All other ports should be closed down. You should only open ports that must be accessible, just as you grant only the permissions you need with IAM

Before network traffic enters or leaves your EC2 instance, it goes through a firewall provided by AWS. The firewalls inspects the network traffic and uses rules to decide whether the traffic is allowed or denied.

AWS is responsible for the firewall, but you’re responsible for the rules. By default, a security group does not allow any **inbound traffic**. You must add your own rules to allow specific incoming traffic.  
A security group contains a rule **allowing all outbound traffic** by default. If your use case requires a high level of network security, you should remove the rule and add your own rules to control outgoing traffic.

- IAM Resource (User, Role, Policy):
  * Identity and Access Management (Authentication & Authorization).
  * Controls access to AWS services and actions (e.g., launching an EC2 instance, reading an S3 bucket).
- Security Group (SG):
  * Network Traffic Filtering (Firewall).
  * Controls network packets entering or leaving a resource (e.g., EC2, RDS).

### Controlling traffic to virtual machines with `security groups`

A **security group** acts as a firewall for virtual machines and other services (RDS databases, or Lambda ENIs).

VPCs does not have a security group.

You will associate a security group with AWS resources, such as EC2 instances, to control traffic. It’s common for EC2 instances to have more than one security group associated with them and for the same security group to be associated with multiple EC2 instances.

A security group consists of a set of rules (not to be confused with IAM rules).

A **Security Group (SG)** is a virtual, stateful firewall that controls the traffic allowed to and from the resources (such as an EC2 instance, RDS database, or load balancer) to which it is attached.  
It is considered the first and most common layer of defense for your individual resources in AWS.

By default, inbound traffic is denied and outbound traffic is allowed.

## Amazon Virtual Private Cloud (VPC)

Creating a private network in the cloud: Amazon Virtual Private Cloud (VPC)

Control network traffic by defining subnets and routing tables. Doing so allows you to specify private networks that are not reachable from the outside.

- `VPC` is about isolating your cloud infrastructure within a public cloud provider (like AWS).
- VPN is about securing and extending a private network over a public network (like the internet)

When you create a VPC, you get your own private network on AWS. Private means you can use the address ranges `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16` to design a network that isn’t necessarily connected to the public internet. You can create subnets, route tables, network access control lists (NACLs), and gateways to the internet or a VPN endpoint.

Route tables & NACL are attached to subnets inside VPC.

We recommend you start with using security groups to control traffic. If you want to add an extra layer of security, you should use NACLs on top. But doing so is optional, in our opinion.

Amazon Virtual Private Cloud supports IPv6 as well. You can create IPv4 only, IPv6 only, or IPv4 and IPv6 VPCs. To reduce complexity, we are sticking to IPv4 in this chapter.

Subnets allow you to separate concerns. We recommend to create at least the following two types of subnets:

- Public subnets—For all resources that need to be reachable from the internet, such as a load balancer of a internet-facing web application
- Private subnets—For all resources that should not be reachable from the internet, such as an application server or a database system

What’s the difference between a public and private subnet? A public subnet has a route to the internet; a private subnet doesn’t.

Every subnet within your VPC must be explicitly or implicitly associated with one Route Table (`AWS::EC2::RouteTable`).

Inside a `AWS::EC2::Route`, a `DestinationCidrBlock: 0.0.0.0/0` means Routes everything (0.0.0.0/0) to the IGW.

---

There’s an important difference between **security groups and NACLs** (Network Access Control Group): security groups are stateful, but NACLs aren’t. If you allow an inbound port on a security group, the corresponding response to requests on that port are allowed as well. A security group rule will work as you expect it to. If you open inbound port 80 on a security group, you can connect via HTTP.

That’s not true for NACLs. If you open inbound port 80 on an NACL for your subnet, you still may not be able to connect via HTTP. In addition, you need to allow outbound ephemeral ports, because the web server accepts connections on port 80 but uses an ephemeral port for communication with the client. Ephemeral ports are selected from the range starting at 1024 and ending at 65535. If you want to make an HTTP connection from within your subnet, you have to open outbound port 80 and inbound ephemeral ports as well.

Another difference between security group rules and NACL rules is that you have to define the priority for NACL rules. A **smaller rule number** indicates a **higher priority**. Rules are evaluated starting with the lowest-numbered rule. When evaluating an NACL, the first rule that matches a package is applied; all other rules are skipped.

---

k

### Default Gateway vs VPN Gateway

The term Gateway (or Default Gateway) refers to the device that acts as the front door for all traffic leaving a local network (LAN) and heading to a foreign network (like the public internet).

Một VPC có một internet gateway, một private subnet có một NAT gateway.

## Internet Gateway

k

## NAT Gateway

A NAT Gateway allows resources in a private subnet to initiate outbound connections to the internet without being directly reachable from it. It is placed in a public subnet and translates the private IP addresses of outgoing traffic to its own public IP.

An `Internet Gateway` attaches to the VPC as a whole, whereas a **Zonal NAT Gateway** is an appliance that lives **inside a subnet** (just like a virtual machine). For a NAT Gateway to forward your private traffic out to the internet, **the NAT Gateway itself needs a path to the Internet Gateway**—which only exists inside a **Public Subnet**.

- You place the NAT Gateway in the Public Subnet: Because it sits inside the Public Subnet, it gets a private IP from that subnet (e.g., `10.0.1.50`), binds your Elastic IP (`54.169.x.x`), and uses the **Public Subnet's Route Table** (`0.0.0.0/0` $\rightarrow$ `igw-...`) to reach the Internet Gateway.
- You point the Private Subnet's Route Table to the NAT Gateway: In your **Private Route Table**, you add `0.0.0.0/0` $\rightarrow$ `nat-...`.

AWS also introduced a **Regional NAT Gateway** mode that operates at the VPC level without needing you to manually pick a public subnet, though the classic zonal NAT Gateway you see in tutorials always sits inside a public subnet.

## Subnet

Every VPC gets a Main Route Table automatically: When you create a VPC (say `10.0.0.0/16`), AWS creates a default Main Route Table containing an unremovable `10.0.0.0/16` $\rightarrow$ `local` rule. That rule tells the implicit router how to forward packets between any subnets inside your VPC.

Each subnet plugs into one Route Table: Every subnet must be associated with exactly one Route Table at a time (either explicitly by you, or implicitly via the Main Route Table).

**Different Route Tables = Different Virtual Routers:** By associating a **Public Subnet** with a Route Table that has `0.0.0.0/0` $\\$rightarrow `igw-...` and keeping a **Private Subnet** on a Route Table _without_ that route, you make the single implicit router behave like two separate routers with different external access rules.

## Terminologies

multifactor authentication (MFA)

The `TLS (Transport Layer Security)` protocol is the industry standard for securing communication over computer networks, most notably the internet.  
It is the updated, more secure version of the older `SSL (Secure Sockets Layer)` protocol, and when you see `HTTPS` in your web browser, you are using TLS.  
TLS operates logically between the Application Layer (Layer 7) and the Transport Layer (Layer 4) of the OSI model.

---

k

## Temporary

created IMA user: `mycli`

create another IMA user: `myuser`

create a stack from cloudformation template named `myvm`