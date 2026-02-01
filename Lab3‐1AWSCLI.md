## Doing things in the CLI
Make a note of the name of your keypair and security group id
- sg-0e13ffa5a00a46287 
- ChadbourneLearnerLab

Find the AMI name of the image you want to launch
- Ubuntu Server 24.04 - ami-0b6c6ebed2801a5cb

Launch an instance:
```
aws ec2 run-instances --image-id ami-0b6c6ebed2801a5cb --count 1 --instance-type t2.micro --key-name ChadbourneLearnerLab --security-group-id sg-0e13ffa5a00a46287  --region us-east-1
```
- "count" indicates only launching one instance
- Had to change `--security-group` to `--security-group-id` and get the id of the security group for it to work