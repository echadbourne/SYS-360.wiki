AWS Sandbox is an AWS Lab

In Cloud Foundations Canvas, scroll down in Modules until you see "Sandbox," Click on that and open the sandbox environment.

`aws sts get-caller-identity` - Show the login identity of your instance

Select "Start Lab," once this is done initializing select "AWS" To open the console home

To launch an EC2 instance, search for EC2 in the top, do to the dashboard, click on instances, Launch Instance
- Name it, other settings Amazon Linux, t3.micro (free tier), default key pair (vockey)
- Create a new security group that allows inbound SSH from anywhere
- Launch it and wait for it to initialize. It can be viewed on the instances page