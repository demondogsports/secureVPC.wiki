A longer example of this can be found [here](https://catalog.workshops.aws/networking/en-US). 

# Setting up the initial VPC

For this example, use the us-east-1 region. 

Select VPC - Create VPC - VPC and More

<img width="434" alt="Screen Shot 2022-08-22 at 2 59 25 PM(1)" src="https://user-images.githubusercontent.com/66703306/190865938-21adc0a4-fb9a-47a5-a7b7-cbaeee693a2b.png">

<img width="434" alt="Screen Shot 2022-08-22 at 2 59 53 PM(1)" src="https://user-images.githubusercontent.com/66703306/190866431-5e6c248f-413c-4b5e-af5e-9c6e73f30965.png">


Discussion:
What is a VPC? [Link](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)


Now, explore what was created:
VPC
Subnets
Route table
NAT gateway
Internet gateway
Default NACL

Discussion:
What is a [NACL V Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html)?

<img width="690" alt="Screen Shot 2022-09-17 at 12 16 53 PM" src="https://user-images.githubusercontent.com/66703306/190866400-3ed06279-9915-4c42-ab11-202d3a16e081.png">



# Define Security Groups



[Image: Screen Shot 2022-08-22 at 2.59.25 PM.png]
secureVPC-public
Be sure to select your newly created VPC
[Image: Screen Shot 2022-08-22 at 3.06.00 PM.png]Edit Inbound rules:
port 22 from your IP addr
port 80 from any
port 443 from any
port 3389 from your IP addr

** Be sure you are not on VPN and / or know if you have split-tunneling, etc. 

Copy to a new security group named secureVPCprivate.

Delete the all traffic rule in Inbound. 
For all other inbound and outbound rules, delete the ip addresses, start typing in sg - and select the public security group. 

Discussion - what this means. 

Launch EC2 Instances


Launch two public VMs
[Image: Screen Shot 2022-08-22 at 3.25.37 PM.png]

[Image: Screen Shot 2022-08-22 at 3.24.55 PM.png]

Edit Network settings to select -

Your new VPC
the Public subnet
Select auto-assign public IP to “enable”
Select existing security group - secureVPCpublic
accept all other defaults. 
[Image: Screen Shot 2022-08-22 at 3.30.18 PM.png]
[Image: Screen Shot 2022-08-22 at 3.27.09 PM.png]View instances. Leave one named webserver, change the other to “jump box”. 

Launch one private VM

Use the same AMI and default instance types. 




In Network settings, select your VPC, then the private subnet. Disable auto-assign public IP.

Select the private security group. 

Accept all other defaults and launch. 

Connecting to our public EC2 instances

Open the jump box instance and note the external IP address. 

In a terminal, chmod 400 <key.pem>. 

Connect to the EC2 via SSH (hint: check the connect page on the instance if you don’t remember the ssh command). 

In another terminal window, first try to ping the IP address of your web server. 

Discussion: what should happen? Did it?

Now connect to your web server via SSH and verify connection. 

Look at your private server and note the internal IP address. 

Can you ping it from the jump box? Why or why not?

Connecting to our private EC2 instance

Transfer your key to the jump box. Sample command:

scp -i mysecurevpc.pem ./mysecurevpc.pem ec2-user@<ip_addr>:

From your jump box, run the command to SSH to the private IP address of the private server. 

Try to curl [google.com](http://google.com/) (http://google.com/) - what happens? Why?

Allowing outbound traffic via NAT

Adjust the outbound rules for the private security group to allow all traffic out to any IP address and test again. 

Discussion - is this the best way to do this? 

Configuring Network ACLs

Edit the default NACL for this VPC as follows (delete the existing allow all rule):

[Image: Screen Shot 2022-08-22 at 3.55.18 PM.png]Test from your jump box: curl [google.com](http://google.com/) (http://google.com/)
What happened?

NACLS are stateful. We need to make another change. What is it?


Wrap-up and Rabbit Holes

Reachability Analyzer

SSM and VPC endpoints (uses 443).