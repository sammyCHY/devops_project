# Introduction to Jenkins

# Introduction To CI/CD

Continuous integration (CI) validates changes through frequent integration, automated builds, and tests. Continuous delivery keeps verified changes ready for release; continuous deployment automatically releases qualifying changes. Jenkins can orchestrate these stages through pipeline jobs.


# What is Jenkins

Jenkins is an automation server that runs jobs and pipelines defined in configuration or code. It can connect to source-control systems, build and test applications, and publish artifacts. Jenkins administrators are responsible for securing the controller, agents, plugins, credentials, and network access.

# Project Pre-requisite

To make the most of this project, learners must have completed foundations Core programs 1 - 3

## Project Goals 

By the end of this Project, learners should have;

- Developed a foundational understanding of Continuous Integration (CI) and Continuous Delivery (CD) principles, and articulate their role in improving software development processes.

- Acquired proficiency in using Jenkins by mastering installation,configuration, and navigation through the Jenkins user interface, and gain hands-on experience in creating and managing Jenkins jobs.

- Learned the basic workflow for automating builds, running tests, and deploying sample applications with Jenkins, including pipeline configuration, tool integration, and Docker-based build steps.


# Project Highlight

- Introduction to CI/CD

- What is Jenkins

- Project Pre-requisites

- Project Goals

- Getting Started with Jenkins

- Jenkins Job

- Creating a Freestyle Project

- Connecting Jenkins To Our Source Code Management

- Configuring Build Trigger

- Creating a Pipeline Job

- Configuring Build Trigger 

- Writing Jenkins Pipeline script

- Installing Docker

- Building Pipeline Script


## Getting Started With Jenkins

Now that I have an idea what Jenkins, let's dive in to installing Jenkins

### Update Package Repositories


```
sudo apt update
```
![Screenshot showing the platform update by using sudo apt update](image/images/sudo-apt-update1.png)


![Screenshot showing the platform update by using sudo apt update](image/images/sudo-apt-update1.png)

Install JDK


```
sudo apt install default-jdk-headless
```

![Screenshot showing the default jdk headless](image/images/sudo-apt-install-default-jdk-headless1.png)


### *Install Jenkins*

```
  sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
```

![Screenshot showing Jenkins installation process](image/images/wget1.png)

![Screenshot showing Jenkins installation process](image/images/wget2.png)

![Screenshot showing Jenkins installation process](image/images/wget3.png)

The command installs Jenkins. It involves importing the Jenkins GPG key for package verification, adding the Jenkins repository to the system's sources, updating packages lists, and finally, installing Jenkins through the package manager (apt-get).

## Check if jenkins has been installed, and it is up and running.

```
sudo systemctl status jenkins
```
![Screenshot showing the Installation status of the Jenkins](image/images/sudo-systemctl-status-jenkins.png)

**On my Jenkins instance, create ne inbound rules for port 8080 in the security group**

By default, jenkins listens on port 8080, I will need create an inbound rule for this in the security group of my jenkins instance.

![Screenshot showing the](image/images/security-inbound-rule.png)

**Set up Jenkins On The Web Console**

i.Input my Jenkins Instance ip address on my web browser i.e.
http://public_ip_address:8080

ii. On my Jenkins instance, check
"/var/lib/jenkins/secrets/initialAdminPassword" to know my password.

![Screenshot showing the Unlock Jenkins](image/images/unlock-jenkins.png)


![Screenshot showing the Unlock Jenkins access](image/images/jenkins-log-access.png)


iii. Installed suggested plugins


![Screenshot showing the installed Jenkins Plugins](image/images/install-plugins-jenkins.png)


iv. Create a user account


![Screenshot showing the installed Jenkins Plugins](image/images/jenkins-login-details.png)


![Screenshot showing the installed Jenkins Plugins](image/images/jenkins-login-details1.png)


![Screenshot showing the installed Jenkins configuration](image/images/instance-configuration.png)


![Screenshot showing the Jenkins configuration is ready](image/images/jenkins-is-ready.png)


v. Log in to jenkins console.


![Screenshot showing the Jenkins console](image/images/jenkins-console.png)