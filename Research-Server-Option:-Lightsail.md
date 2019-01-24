Phu: Research feasibility of AWS server option LightSail.

Estimated Time: 7 
Actual Time: 6
Http: http://35.165.28.237/
Resource : 
Video : https://www.youtube.com/watch?v=MyAbwgU0pew
https://www.youtube.com/watch?v=dUoX9ErIxY4
https://www.youtube.com/watch?v=l_VpA3cmXRg
https://www.youtube.com/watch?v=kwo0HO6RUmk
https://www.youtube.com/watch?v=PF0TQkAUoK0
https://support.plesk.com/hc/en-us/articles/360000471513-How-to-connect-to-Amazon-Lightsail-server-via-SSH-with-a-private-keyhttps://www.linuxtechi.com/install-configure-nginx-ubuntu-18-04-debian-9/
https://www.linuxtechi.com/install-configure-nginx-ubuntu-18-04-debian-9/


FOR
•	Very Low starter price
•	Easy to use
•	Multiple data centers around the world
•	Integrates with other Amazon services
AGAINST
•	Tech support not included in basic plans
•	No automated backup system

AWS (Amazon Web Services) Lightsail is a cloud computing service that you can use to host web applications and website. The technology provides the simplest way to manage Virtual Private Servers. The cloud architecture uses fast SSD-based storage, DNS management services and other features for low prices starting from $5 month. If you are starting out, you can test Amazon Lightsail free for one month.

Prerequisites
An AWS Lightsail account
A domain name

Step 1: Create a Lightsail Instance
Once you sign up with Amazon Lightsail, you can create your first Lightsail Instance.
![](https://hostadvice.com/wp-content/uploads/2018/07/image3-18.png)
I Click on ‘Create Instance’ to run the first VPS server.

You will be prompted to select an Operating System platform. Linux works well for web servers unless you specifically want to use Microsoft technologies such as asp.net.
![](https://hostadvice.com/wp-content/uploads/2018/07/image5-15-e1531492440839.png)

On the ‘select a blueprint’, you can choose an operating system only or an OS bundled with packages such as WordPress. An OS only blueprint is more flexible because it allows you to customize package installation.

Then, I choose Ubuntu 16.04 as the operating system because it is easy to use and you can find many articles about it on the web.
![](https://hostadvice.com/wp-content/uploads/2018/07/image4-17-e1531492510409.png)
Towards the bottom of the screen, choose a plan for your instance, the $5 will work well when starting out.

![](https://hostadvice.com/wp-content/uploads/2018/07/image7-11-e1531492565818.png)
Finally, I name  instance and click ‘Create’ at the bottom of the screen
![](https://hostadvice.com/wp-content/uploads/2018/07/image6-12-e1531492613388.png)

the instance will be created automatically.

Step 2: Installing a web server on Amazon Lightsail Instance
Once The instance is created and I am are sure it is running, I click it to get more details about it. I will see a public IP address and a username that I can use to connect to your instance via SSH.

Up to this point, I only have an operating system on your instance. I need to install the Nginx web server to server website content.

So, on the instance details page, click on ‘Connect using SSH’
![](https://hostadvice.com/wp-content/uploads/2018/07/image2-20-e1531492668336.png)

Then, I enter the following on the command line interface:

$ sudo apt-get update

$ sudo apt-get install Nginx 

Press Y and hit Enter when prompted to confirm the installation

Apache web server will be successfully installed on your instance.

If I enter your instance’s public IP address on My server, I should now see the default Nginx Web page:
![](https://www.nginx.com/wp-content/uploads/2016/08/Welcome-to-NGINX-page.png)

# **Server Block / Virtual Host in Nginx**

***
In nginx Web Server we have virtual hosts concept where we can define details of multiple web sites, similarly in Nginx we have Server blocks means block for each web site, let’s look into the default server block (/etc/nginx/sites-available/default) and then we will create our own site’s server block,
![](https://www.linuxtechi.com/wp-content/uploads/2018/09/Default-Server-Block-Nginx.jpg)
sudo vi /etc/nginx/sites-available/default


**Default-Server-Block-Nginx**

Custom Server Block
Let’s assume I want to create a custom server block for web Server http://35.165.28.237/,

Create a document root using below command,

sudo mkdir  /var/www/Actokids
Create a index.html under Web Server document root,

 sudo vi /var/www/Actokids/index.html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to Actokids</title>
</head>
<body>
<h1>Welcome to Actokids</h1>
<p>ActokidsTest Page running on NGINX Web Server - Ubuntu 18.04</p>
</body>
</html>
Now create your server block by creating a file “actokids.lan” with the following content under the folder /etc/nginx/sites-available

 sudo vi /etc/nginx/sites-available/linuxtechi.lan
server {
    listen 80;
    root /var/www/actokids;
    index index.html;
    server_name http://35.165.28.237/;
}
To activate the above created server block, create a symbolic link from “/etc/nginx/sites-available/actokids.lan” to “/etc/nginx/sites-enabled”

 sudo ln -s /etc/nginx/sites-available/actokids.lan /etc/nginx/sites-enabled
Now restart your nginx service using below command,

sudo systemctl restart nginx
Note: In case you don’t have DNS server then you should add below entries in hosts file of your client machine,
 http://35.165.28.237/