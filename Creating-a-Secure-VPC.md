A longer example of this can be found [here](https://catalog.workshops.aws/networking/en-US). 

# Setting up the initial VPC

For this example, use the us-east-1 region. 

Select VPC - Create VPC - VPC and More

<img width="434" alt="Screen Shot 2022-08-22 at 2 59 25 PM(1)" src="https://user-images.githubusercontent.com/66703306/190865938-21adc0a4-fb9a-47a5-a7b7-cbaeee693a2b.png">

<img width="434" alt="Screen Shot 2022-08-22 at 2 59 53 PM(1)" src="https://user-images.githubusercontent.com/66703306/190866431-5e6c248f-413c-4b5e-af5e-9c6e73f30965.png">




_** Discussion:_
_What is a VPC? [Link](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)_


Now, explore what was created:
* VPC
* Subnets
* Route table
* NAT gateway
* Internet gateway
* Default NACL


_** Discussion: What is a [NACL V Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html)?_

<img width="690" alt="Screen Shot 2022-09-17 at 12 16 53 PM" src="https://user-images.githubusercontent.com/66703306/190866400-3ed06279-9915-4c42-ab11-202d3a16e081.png">



# Define Security Groups

Create: secureVPC-public
Be sure to select your newly created VPC. 

<img width="633" alt="Screen Shot 2022-08-22 at 3 06 00 PM(1)" src="https://user-images.githubusercontent.com/66703306/190866506-e37eb560-d705-4570-8947-30c5e34b4b8f.png">


Edit Inbound rules:
* port 22 from your IP address
* port 80 from any
* port 443 from any
* port 3389 from your IP address

_** Either turn off VPN / or know if you have split-tunneling, etc._

Copy this security group to a new security group named secureVPCprivate.

Delete the all traffic rule in Inbound. 
For all other inbound and outbound rules, delete the IP addresses, start typing in sg - and select the public security group. 

_** Discussion - what does this [mean](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)?_

_For later - how to [visualize](https://aws.amazon.com/blogs/security/how-to-optimize-and-visualize-your-security-groups/) your Security Groups._


# Launch EC2 Instances


Launch two public Virtual Machines

<img width="597" alt="Screen Shot 2022-08-22 at 3 25 37 PM(1)" src="https://user-images.githubusercontent.com/66703306/190866708-c343f559-cc6a-4f1d-80a7-cb1de448d59d.png">

<img width="595" alt="Screen Shot 2022-08-22 at 3 24 55 PM(1)" src="https://user-images.githubusercontent.com/66703306/190866733-fc95f09a-6cbc-4706-967c-5223cde89415.png">


Edit Network settings to select -

* Your new VPC
* The Public subnet
* Select auto-assign public IP to “enable”
* Select existing security group - secureVPCpublic
* Accept all other defaults. 

<img width="704" alt="Screen Shot 2022-08-22 at 3 27 09 PM(1)" src="https://user-images.githubusercontent.com/66703306/190866781-fd2a67dc-854d-4d6a-ac0e-14858ac9e833.png">


View instances. 
Leave one named webserver, change the other to “jump box” or another identifier. 

Now, launch one private Virtual Machine

Use the same AMI and default instance types. 

In Network settings, select your VPC, then the private subnet. Disable auto-assign public IP.

Select the private security group. 

Accept all other defaults and launch. 

<img width="704" alt="Screen Shot 2022-08-22 at 3 30 18 PM(1)" src="https://user-images.githubusercontent.com/66703306/190866849-451655b9-5e8d-48c6-8c0c-3747ac68b823.png">


# Connecting to our public EC2 instances

Open the jump box instance and note the external IP address. 

In a terminal, chmod 400 <key.pem>. 

Connect to the EC2 via SSH (hint: check the connect page on the instance if you don’t remember the ssh command). 

In another terminal window, first try to ping the IP address of your web server. 

_** Discussion: what should happen? Did it?_

Now connect to your web server via SSH and verify connection. 

Look at your private server and note the internal IP address. 

_** Discussion: Can you ping it from the jump box? Why or why not?_

Connecting to our private EC2 instance

Transfer your key to the jump box. Sample command:

scp -i mysecurevpc.pem ./mysecurevpc.pem ec2-user@<ip_addr>:

From your jump box, run the command to SSH to the private IP address of the private server. 

_** Try to curl [google.com](http://google.com/) (http://google.com/) - what happens? Why?_

# Allowing outbound traffic via NAT (Network Address Translation)

Adjust the outbound rules for the private security group to allow all traffic out to any IP address and test again. 

_** Discussion - is this the best way to do this? _

# Configuring Network ACL (Access Control List)

Edit the default NACL for this VPC as follows (delete the existing allow all rule):

<img width="1343" alt="Screen Shot 2022-08-22 at 3 55 18 PM(1)" src="https://user-images.githubusercontent.com/66703306/190866978-e6907782-44d4-468b-a2d6-e9da9c6af1d0.png">


_** Test from your jump box: curl [google.com](http://google.com/) (http://google.com/)_
_What happened?_

NACLS are stateful. We need to make another change. What is it?

_Hint: Ephemeral ports!_

# Wrap-up and Rabbit Holes

Reachability Analyzer

[SSM and VPC endpoints](https://aws.amazon.com/premiumsupport/knowledge-center/ec2-systems-manager-vpc-endpoints/) using port 443.