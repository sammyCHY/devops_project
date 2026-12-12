# Automating Load Balancer Configuration with Shell Scripting

This training guide documents Bash automation for deploying and configuring Apache backend servers and an Nginx load balancer. It also outlines how a Jenkins Freestyle job can invoke the scripts in a lab; it does not describe a production service.

## Automate the Deployment of Webservers

The prior Nginx lab configured two backend servers and a load balancer with manual commands. This exercise moves those repeatable setup steps into Bash scripts and shows how a Jenkins Freestyle job can invoke the automation. Review commands before running them in a disposable lab environment.


# Deploying and Configuring the Webservers

## Deploying and Configuring the Webservers.

The following Bash script automates the repeatable web-server deployment steps:

`#!/bin/bash`

![Screenshot showing Apache package installation and update commands](image/images/sudo-apt-install&update-apache2.png)

- Follow the steps below to run the script:

## Step 1: 
Provision an EC2 instance running Ubuntu 20.04. 

## Step 2: 
For the lab, allow TCP port 8000 only from the Nginx load balancer security group or a trusted test source. Do not expose the backend port to `0.0.0.0/0`.

## Step 3:
Connect to the webserver via the terminal using SSH client.

## Step 4: 
Create the script file and open it in the editor:

`sudo vi install.sh`

Paste the script, press **Esc**, type `:wq`, and press **Enter** to save and exit.

## Step 5:
Change the permissions on the file to make an executable using the command below:

`sudo chmod +x install.sh`

![Screenshot showing execute permission set on the installation script](image/images/apache-execute-file.png)


## Step 6: 
Run the shell script using the command below.

`./install.sh PUBLIC_IP`

![Screenshot showing shell script output for web server 1](image/images/webserver1_exe.png)


![Screenshot showing shell script output for web server 2](image/images/webserver2_exe.png)


![Screenshot showing shell script output for web server 3](image/images/webserver3_exe.png)


![Screenshot showing shell script output for web server 4](image/images/webserver4_exe.png)


![Screenshot showing shell script output for web server 5](image/images/webserver5_exe.png)


![Screenshot showing shell script output for web server 6](image/images/webserver6_exe.png)



## Configure the second backend web server


![Screenshot showing shell script output for web server 1](image/images/webserver1a_exe.png)


![Screenshot showing shell script output for web server 2](image/images/webserver2b_exe.png)


![Screenshot showing shell script output for web server 3](image/images/webserver3c_exe.png)


![Screenshot showing shell script output for web server 4](image/images/webserver4d_exe.png)


![Screenshot showing shell script output for web server 5](image/images/webserver5e_exe.png)


![Screenshot showing shell script output for web server 6](image/images/webserver6f_exe.png)


# Deployment of Nginx as a Load Balancer using Shell script

### Automate the Deployment of Nginx as a Load Balancer using Shell script.

After configuring the two backend web servers, provision a separate Ubuntu 22.04 EC2 instance for Nginx. Allow HTTP on port 80 only from the intended client CIDR, and restrict SSH to a trusted administrator address.


### Deploying and Configuring Nginx Load Balancer

All the steps followed in the **Implementing Load Balancer with Nginx** course has been codified in the script below:

 `#!/bin/bash`

 # Steps to Run the Shell Script.

### Step 1:
On the terminal, open a file nginx.sh using command below:

`sudo vi nginx.sh`

### Step 2: 
Copy and paste the script inside the file.


![Screenshot showing Bash script source file](image/images/second-secript.png)


### Step 3: 
Close the file using the command below:

`esc the shift + :wqa!`

### Step 4:
Change the file permission to make it an executable using the command below:

`sudo chmod +x nginx.sh`

![Screenshot showing execute permission set on the Bash script](image/images/result.png)

### Step 5:
Run the script with the command below:

`./nginx.sh PUBLIC_IP webserver-1 webserver-2`

![Screenshot showing shell script execution](image/images/loadbalancer_exe1.png)



![Screenshot showing shell script execution](image/images/loadbalancer_exe2.png)




![Screenshot showing shell script execution](image/images/loadbalancer_exe3.png)




![Screenshot showing shell script execution](image/images/loadbalancer_exe4.png)


# Verifying the Setup.

## Screenshot for webservers


![Screenshot showing backend web server instances](image/images/webserver-IP2a.png)


![Screenshot showing backend web server instances](image/images/second.png)



![Screenshot showing backend web server instances](image/images/websever-IP2.png)