AWS Sandbox is an AWS Lab

In Cloud Foundations Canvas, scroll down in Modules until you see "Sandbox," Click on that and open the sandbox environment.

`aws sts get-caller-identity` - Show the login identity of your instance

Select "Start Lab," once this is done initializing select "AWS" To open the console home

To launch an EC2 instance, search for EC2 in the top, do to the dashboard, click on instances, Launch Instance
- Name it, other settings Amazon Linux, t3.micro (free tier), default key pair (vockey)
- Create a new security group that allows inbound SSH from anywhere
- Launch it and wait for it to initialize. It can be viewed on the instances page

## SSH to the Instance

Back on the terminal window, select "Details" > Show

<img width="542" height="128" alt="image" src="https://github.com/user-attachments/assets/e0a39b72-4e4e-4773-9ccf-5641459f89ef" />

Download the PEM file

<img width="435" height="87" alt="image" src="https://github.com/user-attachments/assets/094bf734-7b36-4deb-af80-8cd64b85919d" />

In the instances console, select your instance and copy the public ip address

<img width="1023" height="603" alt="image" src="https://github.com/user-attachments/assets/aef0c46b-001a-4ea7-9ec1-b9e4e946a382" />

In Powershell, navigate to where the file is located, and run `ssh -i [filename].pem ec2-user@[public-ip-address]`

