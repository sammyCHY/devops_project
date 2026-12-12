#  Web Stack Implementation (LEMP Stack)
This guide walks through a LEMP stack (Linux, Nginx, MySQL, and PHP) on Ubuntu. Replace `<KEY_FILE>` with your local SSH private-key path and `<EC2_PUBLIC_DNS>` with the address of your own test instance; do not commit private keys or real host details.

`ssh -i <KEY_FILE> ubuntu@<EC2_PUBLIC_DNS>`

![Screenshot showing the access link to the server ssh-i](image/image/ssh-1_key.png) 


## Installing the Nginx Web Server

### Step 1 - Installing the Nginx Web Server:

Nginx serves HTTP requests for static and dynamic web content. This lab uses Ubuntu's `apt` package manager to install and configure the web server.

- First of all, am going to start start updating my server package index by running the command below; `$ sudo apt update` and `sudo apt install nginx`

![Screenshot showing Nginx package update and installation](image/image/sudo_apt_update.png) 

  
![Screenshot showing Nginx package update and installation](image/image/sudo_apt_install_nginx.png) 

After the installation, then observe if it is green and running, which means the installation is correct and successfull.

- The command below is to show the installation status.
- `$ sudo systemctl status nginx`

![Screenshot showing the Nginx installation status](image/image/sudo_systemctl_status_nginx.png) 

Before we can receive any traffic by our Web Server, we need to open `TCP PORT 80` which is default port that web brouser use to access web pages in the internet. However, we all know, we have TCP port22 open by default on our EC2 machine to accces it via SSH, so we need to add a rule to EC2 configuration to open inbound connection through port 80:


![Screenshot showing the add rule on EC2 configuration](image/image/edit_inbound.png) 

After confirming the success running of our server,firstly, I will check how to access it locally in the Ubuntu shell by running the command bellow.

`$ curl http://localhost:80`
or 
`$ curl http://127.0.0.1:80`

![Screenshot showing running Ubuntu shell](image/image/curl_http.png) 



![Screenshot showing the running Ubuntu shell](image/image/curl_http2.png) 


Now, it's time to test how our Nginx server can respond to requests from the internet by Opening a web browser and try to access the following url.

`http://<public-IP-Address>:80`


![Screenshot showing the Nginx server responds to internet](image/image/http_public_ip.png) 


## Installing MYSQL

### Step 2- Installing MYSQL

Now that I have my server up and running, I need to install a Database Management System (DBMS) to be able to manage data my site in a rational database.

However, I will use `apt` to acquire and install the software:

Bellow is the command to achieve that.

`$ sudo apt install mysql-server`


![Screenshot showing the installation of MySQL](image/image/sudo_apt_install_mysql-server.png) 


After the installation, log into the MYSQL console by typing the command bellow.

`$ sudo mysql`

![Screenshot showing the installation of MySQL](image/image/sudo_mysql.png) 


To exit MYSQL shell with: run the command.
`mysql> exit`

Start the interactive script by running:

`$ sudo mysql_secure_installation`

![Screenshot showing the interactive script on MySQL](image/image/sudo_mysql_secure_installation.png) 


![Screenshot showing the interactive script on MySQL](image/image/sudo_mysql_secure_installation2.png) 


![Screenshot showing the interactive script on MySQL](image/image/sudo_mysql_secure_installation3.png) 


![Screenshot showing the interactive script on MySQL](image/image/sudo_mysql_secure_installation4.png) 

After I have finished the installation, I have to test if I will be able to login to my MYSQL console by typing the command bellow:

`$ sudo mysql -p`

![Screenshot showing the login on MySQL console](image/image/sudo_mysql-p_tilldown.png) 

MYSQL Server is now installed and secured. Next. I will install PHP, the final component in the LEMP Stack Project.

#  Installing PHP

## Step 3 - Installing PHP

I have Nginx installed to serve my content and MYSQL installed to install and manage my data. Now am proceeding to install PHP to process code and generate dynamic content for the web server.

Nginx requires an external program to handle PHP processing and act as a bridge between the PHP interpreter itself and the web server. This allows for a better overall performance in most PHP-based websites, but it requires additional configuration. I will need to install `php-fpm`, which stands for PHP fast CGI process manager"  and tell Nginx to pass PHP requests to this software for processing. Additionally, you will need `php-mysql`, a PHP module that allows PHP to communicate with Mysql-based database. Core PHP packages will automatically bi installed as dependencies.

To install these 2 packages at once, I need to run the command bellow.

`$ sudo apt install php-fpm php-mysql`


![Screenshot showing the PHP installation](image/image/sudo_apt_install_php-fpm_php-mysql.png) 

#  Configuring Nginx to Use PHP Processor

### Step 4 - Configuring Nginx to Use PHP Processor

In this guide, I will use **ProjectLEMP** as an example domain name.
On Ubuntu 20.04, Nginx has one server block enabled by default and is configured to serve documents out of a directory at `/var/www/html`. for the your_domain website, leaving `/var/www/html` in place as the default directory to be served if a client request does not match any other sites.

Am creating the root web directory for `Your_domain` as follows:

`$ sudo mkdir /var/www/projectLEMP`

![Screenshot showing the root directory to domain](image/image/sudo_mkdir_var_wwww_projectlemp.png)

Next is to assign ownership of the directory with the $USER environment variable, which will refernce my current system user:

`$ sudo chown -R $USER:$USER /var/www/projectLEMP`

Thereafter, I have to open new configuration file in Nginx's `sites-availabel` directory using preferred command-line editor. Here, I will use `nano` :

`$ sudo nano /etc/nginx/sites-available/projectLemp`


I have to activate configuration by linking to the config file from Nginx's `sites-enabled` directory:

`$ sudo ln -s /etc/nginx/sites-available/projectLEMP /etc/nginx/sites-enabled/`

However, this will tell Nginx to use the configuration next time it is reloaded. I have to test my configuration for syntax errors by typing:

`$ sudo nginx -t`

![Screenshot showing Nginx configuration](image/image/sudo_nginx-t.png) 


Notice, If I want to disable default Nginx host that is currently configured to listen on port 80, then, I have to run this command bellow.

`sudo unlink /etc/nginx/sites-enabled/default`

If I have to reload Nginx, then I have to run this command:

`$ sudo systemctl reload nginx`

My new website is now active, but the web root/var/www/projectLEMP is still empty. I create an index.html file in this location so that I can test my new server block works as expected:

![Screenshot showing the new website](image/image/http_lemp.png) 



#  Testing PHP with Nginx

Step 5 - Testing PHP with Nginx
At this point LEMP stack is now completely installed and fully operational.
I have to create a test PHP file in my document root. I will open a new file called `info.php` within my document root in my text editor: run the command bellow.

`$ nano /var/www/projectLEMP/info.php`

![Screenshot showing the valid PHP code](image/image/nano_var_www.png) 


Bellow is the assessment of web browser by visiting the domain name or the public IP address to view the set up in the Nginx configuration file.


![Screenshot showing the Nginx configuration](image/image/info_php.png)


If I have to remove the PHP environment and the Ubuntu server. Then, I can use `rm` to remove the file:

`$ sudo rm /var/www/domain/info.php`

![Screenshot showing the remove of PHP file](image/image/sudo_rm_projectLEMP.png)



#  Retrieving data from MYSQL database with PHP

### Step 6 - Retrieving data from MYSQL database with PHP.

In this phase I create a test database (DB) with simple "To do list" and configure access to it, so that the Nginx website would be able to query data from the **DB** and display it.

I will create a database named **example_database** and a user named **example_user** 

First, connect to the MYSQL console using the **root** account:

`$ sudo mysql`

![Screenshot showing the connect to MySQL root](image/image/sudo_mysql.png)


Thereafter, I have to exit MYSQL shell with the command bellow:
 `Mysql> exit`

![Screenshot showing the MySQL shell exit command](image/image/mysql_exit.png)


I have to test if the new user has the proper permissions by logging in to MYSQL console again, this time using the custom user credentials:

`$ mysql -u example_user -p`

![Screenshot showing the permission to MySQL](image/image/mysql_show_database.png)


Next, I will create a test table named **todo_list**. From the MYSQL console.


To confirm that the data was successfully saved to my table, I have to run:
`mysql> SELECT * FROM example_database.todo_list;`

The command below is the output:

![Screenshot showing the todo_list output](image/image/mysql_output.png)


After confirming that I have a valid data in my test table, then, I can exit the MYSQL console:

`mysql> exit`

![Screenshot showing the MySQL exit](image/image/mysql_exit2.png)


I have saved and closed the file when done editing.

To access the page in my web browser by visiting the domain name or public IP address configured on the created website, followed by  `/todo_list.php:`


![Screenshot showing the domain name or public IP configured on the todo_list.PHP](image/image/http_todo_list_php.png)


The message displayed above simply means the PHP environment is ready and interact with the MYSQL server.

Therefore this project is designed to build a flexible foundation for serving PHP websites and applications to the end user and visitors. However, using Nginx as webserver and MYSQL as database management system.



