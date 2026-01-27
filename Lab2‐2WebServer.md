## Install and configure the web server

 - `sudo yum install httpd -y`
 - `sudo systemctl enable httpd.service`
 - `sudo mkdir /var/www/html/SimpleWebsite`

Insert the following:
```
<html>
    <head>
        <title>EC2 Web Server</title>
    </head>
    <body>
        <h1>EC2 Web Server</h1>
        <p>This is Beth's web server!</p>
    </body>
</html>
```

Connect to the site via public ip 

<img width="540" height="181" alt="image" src="https://github.com/user-attachments/assets/7ffddaea-eba6-48e4-85f6-6e45a5c1db60" />

## Make a new user + Update SSH settings

Make a new user: `useradd test`

Set the password: `passwd test`

In `/etc/ssh/sshd_config.d/` I made a new file called `nonroot-password.conf` with the following contents:
```
PasswordAuthentication yes
PermitRootLogin prohibit-password
```
- This allows any non-root users to log in with a password, and restricts logins to the root user to ssh key only
- I did it this way because newer versions of ssh allow for files to be made in the `sshd_conf.d` directory for specific settings, rather than needing to edit the original `ssh_config` file

Restart the ssh daemon with `sudo systemctl restart sshd` and the new settings should take effect

Login with your new user!

<img width="630" height="274" alt="image" src="https://github.com/user-attachments/assets/9dd3d112-87a1-4b34-aa15-0ec9e4800e23" />



