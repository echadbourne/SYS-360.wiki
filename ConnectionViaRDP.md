## RDP

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-rdp.html

To connect to a Windows host via RDP, first make sure you have an RDP client installed, windows has Remote Desktop Connection by default

On the instances page, select the instance, then "Connect," and select the RDP tab. On the bottom of the page, there is an "acquire password" option, make sure the correct user is selected (in this case, Administrator) and select that. Use your private key file to decrypt and copy the password.

Once you have the password, download the RDP file, open it, and use the password you copied to connect to the instance.
