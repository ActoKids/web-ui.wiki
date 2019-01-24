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

Up to this point, I only have an operating system on your instance. I need to install the Apache web server to server website content.

So, on the instance details page, click on ‘Connect using SSH’
![](https://hostadvice.com/wp-content/uploads/2018/07/image2-20-e1531492668336.png)

Then, I enter the following on the command line interface:

**2. Installing Apache**
To install Apache, install the latest meta-package apache2 by running:

**sudo apt update**
**sudo apt install apache2**
After letting the command run, all required packages are installed and we can test it out by typing in our IP address for the web server.
![](https://tutorials.ubuntu.com/es6-bundled/src/codelabs/install-and-configure-apache/img/b02f344d095f2868.png)


If you see the page above, it means that Apache has been successfully installed on your server! Let's move on.

**3. Creating Your Own Website**
By default, Apache comes with a basic site (the one that we saw in the previous step) enabled. We can modify its content in /var/www/html or settings by editing its Virtual Host file found in /etc/apache2/sites-enabled/000-default.conf.

We can modify how Apache handles incoming requests and have multiple sites running on the same server by editing its Virtual Hosts file.

Today, we're going to leave the default Apache virtual host configuration pointing to www.example.com and set up our own at gci.example.com.

So let's start by creating a folder for our new website in /var/www/ by running

sudo mkdir /var/www/gci/
We have it named gci here but any name will work, as long as we point to it in the virtual hosts configuration file later.

Now that we have a directory created for our site, lets have an HTML file in it. Let's go into our newly created directory and create one by typing:

cd /var/www/actorkids/
nano index.html
Paste the following code in the index.html file:

<html>
<head>
  <title> Ubuntu rocks! </title>
</head>
<body>
  <p> I'm running this website on an Ubuntu Server server!
</body>
</html>
Pretty cool, right?

Now let's create a VirtualHost file so it'll show up when we type in http://35.165.28.237

**4. Setting up the VirtualHost Configuration File**
We start this step by going into the configuration files directory:

cd /etc/apache2/sites-available/
Since Apache came with a default VirtualHost file, let's use that as a base. (gci.conf is used here to match our subdomain name):

sudo cp 000-default.conf gci.conf
***

Now edit the configuration file:

sudo nano actorkids.conf
We should have our email in ServerAdmin so users can reach you in case Apache experiences any error:

ServerAdmin 
We also want the DocumentRoot directive to point to the directory our site files are hosted on:

DocumentRoot /var/www/actorkids/
The default file doesn't come with a ServerName directive so we'll have to add and define it by adding this line below the last directive:

Servergci.example.comName 
This ensures people reach the right site instead of the default one when they type in gci.example.com.

Now that we're done configuring our site, let's save and activate it in the next step!

**5. Activating VirtualHost file**
After setting up our website, we need to activate the virtual hosts configuration file to enable it.
We do that by running the following command in the configuration file directory:

`sudo a2ensite actorkids.conf`
You should see the following output

Enabling site actorkids.
To activate the new configuration, you need to run:
  service apache2 reload
root@ubuntu-server:/etc/apache2/sites-available#
To load the new site, we restart Apache by typing:

service apache2 reload
End result
![](https://tutorials.ubuntu.com/es6-bundled/src/codelabs/install-and-configure-apache/img/c82cc5ce84b132eb.png)
Now is the moment of truth, let's type our hostname in a browser.

Hooray!

