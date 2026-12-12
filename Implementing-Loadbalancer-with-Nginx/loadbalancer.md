# Implementing Loadbalancer with Nginx.

This lab configures Nginx as a reverse proxy and load balancer for two Apache web servers on Ubuntu EC2 instances. It demonstrates backend health checks and request distribution in a small test environment.

# Setting up a Basic Load Balancer:

- The exercise provisions two Ubuntu EC2 instances, installs Apache, and serves a test page on port 8000. Allow backend traffic on port 8000 only from the load balancer's security group; avoid exposing backend instances directly to the internet.

- Next provision another EC2 instance running **Ubuntu 22.04**, this time, I will install *Nginx* and configure it to act as a load balancer distributing traffic across the webservers.

### Step 1: Provisioning EC2 instance.

- Open AWS Management Console, click on EC2. Scroll down the page and click on Launch instance:

Console

- Under Name, provide a unique name for each webservers:

![Screenshot showing EC2 instance launch form](image/images/launch-instance.png)

- Under key pair. click on create a new key pair, although, I already have a key pair which I will use for all the instances created for this lesson:

### Step 2 Open Port 8000:
The Apache backends listen on port 8000, while Nginx accepts client HTTP traffic on port 80. Configure the backend security groups to allow port 8000 only from the Nginx load balancer, not from `0.0.0.0/0`.
The prompt below is steps to attain the result.

- Click on the instance ID to get the details of the EC2 instance.

![Screenshot showing the instance ID](image/images/id_webserver.png)

- On the same page, scroll down and click on security:

![Screenshot showing the server security group](image/images/security-rule.png)

- Click on security group:

- On the top of the page clickon Action and select Edit inbound rules:

- Add the rules:

- Click on save rules:


### Step 3: Install Apache Webserver:

After provisioning both of our servers and have opened the necessary ports, Its time to install apache software on both server. To do so I have to first connect to each of the server via ssh. Then I can now run commands on the terminal of my webservers.

- Connecting to the webserver: T o connect to the webserver,click on the instance Id, at the top of the page click on connect.

![Screenshot showing the instance ID](image/images/id_webserver.png)

- Next copy the ssh command below:

**copy-ssh-command**

- Open a terminal in the local machine, cd into the Downloads folder. Paste the copied ssh command in the previous step.

![Screenshot showing the ssh client connect](image/images/ssh-client-connect.png)


- Click on enter and type yes when prompt display. After that, I have to be connected to a terminal on my instance.


![Screenshot showing the ssh server terminal connect](image/images/ssh-server.png)

- Next install apache with the command below:

`sudo apt update -y && sudo apt install apache2 -y`

![Screenshot showing the update and install apache](image/images/sudo-apt-update&sudo-apt-install-apache1.png)


![Screenshot showing the update and install apache](image/images/sudo-apt-update&sudo-apt-install-apache2.png)


- Verify That the apache is running using the command below:

`sudo systemctl status apache2`

![Screenshot showing the apache status](image/images/sudo-systemctl-status-apache2.png)


### Step 4: Configure Apache to server a page showing its public IP:

However, I have to start by configuring **Apache** webserver to serve content on port 8000 instead of its default which is port 80. Then I will create a new index.html file. The file will contain code to display the public IP of the **EC2** instance. I will then override apache webserver's default html file with my new file.

- Configuring Apache to Serve content on port 8000:

 - 1. Using text editor (eg vi, nano) open the file /etc/apache2/ports.confi

 **Copy Below Code**

 `sudo vi /etc/apache2/ports.conf`

 - 2. Add a new Listen directive for port 8000: First type **i** to switch the editor to insert mode. Then add the listen directive. Then save the file.

 ![Screenshot showing the apache file config](image/images/sudo-apache2-port-config.png) 


 - 3. Next open the file /etc/apache2/sites-available/000-default.confi and change port 80 on the virtualhost to 8000 like the screenshot below:

 `sudo vi /etc/apache2/sites-available/000-default.conf`

 ![Screenshot showing the virtualhost port config](image/images/sudo-apache2-default-config.png)


- 4. Close the file by first pressing the **esc** key on the keyboard then the command below:

`:wqa!`

- 5. Restart apache to load the configuration using the command below:

`sudo systemctl restart apache2`

- Creating a new html file:

- 1. Open a new **index.html** file with the command below:

`sudo vi index.html`

- 2. Open the file in `vi`, switch to insert mode, and add the HTML below. Replace `<BACKEND_PUBLIC_IP>` with the public IPv4 address of this EC2 instance, then save the file. Do not include an address belonging to another host. 

![Screenshot showing the HTML IP replace](image/images/html-ip-replace.png)


- 3. Change file ownership of the index.html file with the command below:

`sudo chown www-data ./index.html`

- Overriding the Default html file of Apache Webserver:

- 1. Replace the dafault html file with the new created html file using the command below:

`sudo cp -f ./index.html /var/www/html/index.html`

- 2. Restart the webserver to load the new configuraion using the command below :

`sudo systemctl restart apache2`


![Screenshot showing the comand to restart apache](image/images/sudo-systemctl-restart-apache2.png)

- 3. Exactly the page below suppose to display on the browser.

![Screenshot showing backend web server instances configuration display](image/images/welcome-ec2-instance.png)


## Step 5:  Configuring Nginx
 
 - Provision an Ubuntu EC2 instance for Nginx. Allow HTTP on port 80 from the intended client range and restrict SSH to a trusted source CIDR. Keep administrative ports private. 

 - Next ssh into the instance. Again refer to the previous steps to accomplish this project.

 - Install Nginx into the instance using the command below:

 `sudo apt update -y && sudo apt install nginx -y` 

 - Verify that the Nginx is installed with the command below:


 ![Screenshot showing Nginx package installation and update](image/images/sudo-apt-update&sudo-apt-install-nginx1.png)



 ![Screenshot showing Nginx package installation and update](image/images/sudo-apt-update&sudo-apt-install-nginx2.png)

 To verify that Nginx is installed with the command below:

 `sudo systemctl status nginx` 

 ![Screenshot showing the status of the installed Nginx](image/images/sudo-systemctl-status-nginx.png)


 - Open Nginx configuration file with the command below:

 `sudo vi /etc/nginx/conf.d/loadbalancer.conf`

- Paste the configuration file below to configure nginx to act like a load balancer. A screenshot of an example config file is shown below: I have to edit the file and provide necessary information like the server IP address etc.


![Screenshot showing the load balancer configuration](image/images/nginx-configuration-loadbalancer.png)


**Upstream backend_servers** defines a group of backend servers. The **server** lines inside the upstream block list the addresses and ports of the backend servers. **Proxy_pass** inside the **location** block sets up the load balancing, passing the requests to the backend servers. The **proxy_set_header** lines pass necessary headers to the backend servers to correctly handle the requests.

- Testing the configuration with the command below:

`sudo nginx -t`

![Screenshot showing the Nginx loadbalancer config](image/images/sudo-nginx-t.png)


- If there are no errors, restart Nginx to load the new configuration with the command below:

`sudo systemctl restart ngix`

![Screenshot showing the command to restart Nginx](image/images/sudo-systemctl-restart-nginx.png)


- Paste the public IP address of Nginx load balancer, the same webpages served by the webservers suppose to display.


![Screenshot showing the webpages displays](image/images/nginx-loadbalancer-webpage.png)