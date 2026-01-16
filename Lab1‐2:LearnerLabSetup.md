Go to the Learner Lab course, launch the Learner Lab from the link. Start the lab, launch the AWS Console with the AWS Button

## Step 1: Create a Key Pair
1. Navigate to the EC2 Console (Select from Services)
   - Choose Key Pairs > Create Key Pair
   - Name it (I named mine "LastnameLearnerLab")
2. Save the Private Key (It is automatically downloaded by the browser)
3. If you use Linux or MacOS, set the permissions of the file: `chmod 400 [filename].pem

## Step 2: Create a Security Group
1. Start by getting the public IP address of your local computer
2. Still in the EC2 console, navigate to Security Groups
3. Create a Security Group
   - Enter a name that is easy to remember, such as [username]_SG_useast1
   - In VPC List, select the default for the Region
4. Create Inbound Rules
   - Choose HTTP from the type list and set the source to Anywhere
   - Choose HTTPS from the type list and set the source to Anywhere
   - Choose SSH from the type list and either choose "My IP" for the source, or select "Custom" and input your public IP

<img width="1246" height="728" alt="image" src="https://github.com/user-attachments/assets/1b811739-1f9f-4eb4-ab2a-67599f4a07a4" />

5. Create the security group
