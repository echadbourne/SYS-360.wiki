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

[]




