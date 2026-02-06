## Beginning

Install AWS CLI2 for your OS: https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html
- Check if it is installed with `aws --version`

## Credentials

Run the learner lab, and in the "AWS Details" section show the CLI details. Put these in the file `%USERPROFILE%\.aws\credentials` in windows, or `~/.aws/credentials` in Linux/MacOS
- If the folder is not present, run `aws configure` and enter dummy values, these will be replaced

Put the following in the `.aws\config` file:
```
[default]

region = us-east-1
```
**The credential values change every 4 hours or every time you launch aws, so they will need to be replaced often**

## Doing things in the CLI
Make a note of the name of your keypair and security group id
- sg-0e13ffa5a00a46287 
- ChadbourneLearnerLab

Find the AMI name of the image you want to launch
- Ubuntu Server 24.04 - ami-0b6c6ebed2801a5cb
- Windows Server 2025 - ami-06b5375e3af24939c

Launch an instance:
```
aws ec2 run-instances --image-id ami-0b6c6ebed2801a5cb --count 1 --instance-type t2.micro --key-name ChadbourneLearnerLab --security-group-id sg-0e13ffa5a00a46287  --region us-east-1
```
- "count" indicates only launching one instance
- Had to change `--security-group` to `--security-group-id` and get the id of the security group for it to work

## Connecting to the instance

Once the instance is live, run `aws ec2 describe-instances` and note down the "PublicDnsName:"

<img width="871" height="611" alt="image" src="https://github.com/user-attachments/assets/84a6c422-8f95-41d7-b81d-c488fac5e706" />

Connect via ssh: `ssh -i [keyname] ubuntu@[publicdns]`

## Terminating an instance

Note the instance id: i-065061ac1232050a5

# Describe Instances:
```
aws ec2 describe-instances --filters Name=instance-state-name,Values=running --query "Reservations[*].Instances[*].{name: Tags[?Key=='Name'].Value, instance_id: InstanceId}"
```
- Shows the name and ID of running instances

<img width="940" height="315" alt="image" src="https://github.com/user-attachments/assets/df92782c-6d64-41ce-8a7f-45d03bb59914" />

```
aws ec2 describe-instances --filters Name=instance-state-name,Values=running --query "Reservations[*].Instances[*].{name: Tags[?Key=='Name'].Value, instance_id: InstanceId, public_ip_address: PublicIpAddress}"
```
- Adds in the public ip address of the instance

```
aws ec2 describe-instances --filters Name=platform,Values=windows --query "Reservations[*].Instances[*].{name: Tags[?Key=='Name'].Value, instance_id: InstanceId}"
```
- Only shows information for Windows instances