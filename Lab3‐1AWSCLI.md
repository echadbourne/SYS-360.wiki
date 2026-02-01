## Doing things in the CLI
Make a note of the name of your keypair and security group
- echadbourne_SG_useast1
- ChadbourneLearnerLab

Find the AMI name of the image you want to launch
- Ubuntu Server 24.04 - ami-0b6c6ebed2801a5cb

Launch an instance:
```
aws ec2 run-instances --image-id ami-0b6c6ebed2801a5cb --count 1 --instance-type t2.micro --key-name ChadbourneLearnerLab --security-groups echadbourne_SG-useast1 --region us-east-1
```
- "count" indicates only launching one instance