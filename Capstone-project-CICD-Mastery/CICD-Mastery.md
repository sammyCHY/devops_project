# Automating Deployment of an E-Commerce Website

## Capstone Project: CI/CD Mastery

**Project Scenario**

This training capstone documents a Jenkins CI/CD pipeline for a sample web application. It covers Jenkins setup, source-control integration, build triggers, Docker image creation, and deployment steps. Restrict Jenkins and application access to trusted networks while working through the lab.

### Pre-requisite

- Knowledge of Jenkins essentials.

- Completion of Introduction to Jenkins,Jenkins freestyle Project, and Jenkins Pipeline Job mini projects.

### Project Deliverables

### Documentation:

- Detailed documentation for each Jenkins component setup.

- Explanation of security measures implemented at each step.


### Demonstration:

- Detailed documentation for each Jenkins component setup.

- Explanation of security measures implemented at each step.

### Demonstration:

- Live demonstration of the CI/CD pipeline.

## Project Components

1. **Jenkins Server Setup**.

**Objective:** Configure Jenkins Server for CI/CD pipeline automation.

![Screenshot showing the configured Jenkins server dashboard](image/images/jenkins-server-setup.png)

### Steps:

# Install Jenkins on a dedicated server.

Installation of Jenkins on a dedicated server is a straightforward process. Here's a step-by-step guild tailored for real-world deployment:

Step 1: Server Preparation

1. **Provision the Server:** Create a dedicated server ready with a supported operating system (Linux is Preferred, such as Ubuntu or CentOS).

2. **Update system Packages:**

   - For Ubuntu/Debian-based systems:

   ```
   sudo apt update && sudo apt upgrade -y
   ```
![Screenshot showing server package update output](image/images/sudo-apt-update1.png)

![Screenshot showing server package update output](image/images/sudo-apt-update2.png)

 
3. **Install Java:** Jenkins requires Java to run.
    - Install OpenJDK (Preferred):
      - For Ubuntu/Debian:
        
        ```
        sudo apt install openjdk-11-jdk -y
        ```
     
![Screenshot showing OpenJDK installation output](image/images/sudo-apt-install-default-jdk-endless1.png)


![Screenshot showing OpenJDK installation output](image/images/sudo-apt-install-default-jdk-endless1.png)

    **Step 2: Install Jenkins**

      On Ubuntu/Debian:

      1. Add Jenkins Repository: Get the Jenkins repo on the official site.
```
sudo wget -O /usr/share/keyring/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyring/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
```
The command above installs Jenkins. It involves importing the Jenkins GPG key for package verification, adding the Jenkins repository to the system's sources, updating package lists, and finally, installing Jenkins through the package manager (apt-get).


![Screenshot showing Jenkins installation process](image/images/sudo-wget-jenkins1.png)


![Screenshot showing Jenkins installation process](image/images/sudo-wget-jenkins2.png)


![Screenshot showing Jenkins installation process](image/images/sudo-wget-jenkins3.png)

**Check if Jenkins has been installed, and it is up and running**

```
sudo systemctl status jenkins
```
![Screenshot showing Jenkins service status](image/images/sudo-systemctl-status-jenkins.png)


********************************************

# Set up necessary Plugins (Git, Docker, etc.).

Setting up necessary plugins like Git, Docker, and others in Jenkins is crucial for integrating version control, containerization, and other tools into my CI/CD Pipelines. Here's a step-by-step guide to set up these plugins:

**step 1: Access Jenkins Plugin Manager**
  
1. Login in to the Jenkins server at      
`http://<my_server_ip>:8080`

![Screenshot showing the Jenkins initial sign-in screen](image/images/unlock-jenkins-by-adminpassword.png)

- Run the command below to retrieve the initial Jenkins administrator password. Treat it as a secret and remove it from any terminal recordings or screenshots before sharing them.

```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
![Screenshot showing Jenkins initial administrator password retrieval](image/images/sudo-cat-jenkins-adminpassword.png)


![Screenshot showing the Jenkins initial sign-in screen](image/images/unlock-jenkins-by-adminpassword2.png)


![Screenshot showing the Jenkins plugin setup page](image/images/customize-jenkins.png)


After the Selection of the customized page to install all the plugins, then the next page is to configure the user name and password to access the Jenkins platform.

![Screenshot showing Jenkins administrator account setup](image/images/getting-started-admin-user.png)


Next is access into the Jenkins Platform.

![Screenshot showing Jenkins initial setup completion screen](image/images/jenkins-ready.png)


2. Navigate to the **Manage Jenkins -> Manage Plugins**. 

![Screenshot showing Jenkins plugin management page](image/images/manage-jenkins-plugins.png)

- Follow the Image description below to install all the recommended Jenkins Plugins (Git, Docker Pipeline.)


![Screenshot showing Jenkins plugin selection screen](image/images/available-plugins.png)


![Screenshot showing Jenkins plugin selection screen](image/images/available-plugins.png)


After, selecting the installation of Git plugins then, repeat the same procedure to install "Docker-Pipeline".

![Screenshot showing Jenkins Docker Pipeline plugin installation](image/images/Docker-pipeline-plugins1.png)

![Screenshot showing Jenkins Docker Pipeline plugin installation](image/images/Docker-pipeline-plugins-installed.png)


# Configure Jenkins with required security measures.

On my Jenkins instance, I need to create a new rules for port 8080 in the security group

- Jenkins commonly listens on TCP port 8080 in this lab. Restrict inbound access to a trusted administrator IP range or private network; do not expose the Jenkins administration interface to the public internet.

![Screenshot showing the inbound security rule of the Jenkins instance](image/images/inbound-security-rule.png)

  ### Instruction for Jenkins:

  - Document the steps for Jenkins installation.

  - Details the plugin installation and configuration.

  - Outline security measures applied to the Jenkins server.


  ***********************

2. # Source Code Management Repository Integration**

  **Objective:** Connect Jenkins to the version control system for source code management.

  **Steps:**

  ### Integrate Jenkins with the source code management repository (e,g., GitHub, Bitbucket).

    Integrating Jenkins with a source management (SCM) repository like GitHub or Bitbucket is essential for automating builds, tests, and deployments.

**Step 1: Install the Necessary Plugins**
    1. Navigate to Manage Jenkins -> Manage Plugins.

    2. Install the following plugins based on my SCM:

        - Git Plugin: For general Git repository integration

        - GitHub Integration Plugin: For GitHub-specific features (webhooks, build triggers, etc.).

**Step 2: Set Up Credentials**

  Jenkins requires credentials to connect to my repository.

  1. Generate Access Credentials:
  
      - GitHub:

        1. Create a repository-scoped GitHub credential with only the permissions required by Jenkins. Prefer a fine-grained token or GitHub App credentials and store the secret in Jenkins Credentials; never include its value in screenshots or repository files.

The procedure to carry out the settings above.

![Screenshot showing GitHub settings for connecting Jenkins to source control](image/images/github-account-settings.png)


![Screenshot showing GitHub settings for connecting Jenkins to source control](image/images/developer-settings.png)


![Screenshot showing GitHub settings for connecting Jenkins to source control](image/images/generate-new-token.png)


![Screenshot showing GitHub settings for connecting Jenkins to source control](image/images/generate-new-token-classic-final.png)

After creation, copy the credential directly into Jenkins Credentials. GitHub may show a token value only once; do not paste it into this guide or commit it to the repository.

![Screenshot showing GitHub settings for connecting Jenkins to source control](image/images/my-token-created1.png)

![Screenshot showing GitHub settings for connecting Jenkins to source control](image/images/my-token-created2.png)

![Screenshot showing GitHub settings for connecting Jenkins to source control](image/images/my-token-created3.png)

![Screenshot showing GitHub settings for connecting Jenkins to source control](image/images/my-token-created4.png)

![Screenshot showing token created](image/images/token-generated.png)


2. **Add Credentials in Jenkins:**

    1. Navigate to **Manage Jenkins -> Manage Credentials**.

![Screenshot showing Jenkins credentials setup for source control](image/images/source-code-management-jenkins-credential1.png)


![Screenshot showing Jenkins credentials setup for source control](image/images/source-code-management-jenkins-credential2.png)


    2. Select the appropriate scope (Global or folder-specific).

![Screenshot showing Jenkins credentials setup for source control](image/images/source-code-management-jenkins-credential3.png)

    3. Add a new credential:

        - **Kind:** Select **Secret text** for a token and store it as a Jenkins credential. Grant only the repository permissions needed for the pipeline.

        - ID: Enter a recognizable ID for later use.

        - Description: Provide details for easy identification.

     In the Jenkins platform, I have to create my first build job.

     From the dashboard menu on the left side, click on the new item

     ![Screenshot showing the first build on the Jenkins](mage/images/my-first-job.png)  

### Connecting Jenkins To Our Source Code Management

Now that I have created my first project on Jenkins , let me connect Jenkins with github.


![Screenshot showing the connection of Jenkins to GitHub](image/images/connect-jenkins-with-github.png)

Save the configuration and "build now" to connect jenkins to my repository.

![Screenshot showing Jenkins job build result after connecting the GitHub repository](image/images/build-connect-jenkins-github-repo1.png)


![Screenshot showing Jenkins job build result after connecting the GitHub repository](image/images/build-connect-jenkins-github-repo2.png)


![Screenshot showing Jenkins job build result after connecting the GitHub repository](image/images/build-connect-jenkins-github-repo3.png)
 

### Configure webhooks for automatic triggering of Jenkins builds.

Webhooks allow Jenkins to automatically start a build whenever changes are pushed to a source code repository.

  1. Enable Webhook Triggering in Jenkins

  Before setting up webhooks, ensure Jenkins is configured to accept webhook requests.

### Configuring Build Trigger

As an Engineer, I need to be able to able to automate things and make our work easier in possible ways. I have connected `jenkins` to `jenkins-scm`, but I cannot run a new build with clicking on `Build Now`. To eliminate this, I need to configure a build trigger to `my jenkins first job`. with this, jenkins will run a new build anytime a change is made to my github repository.

Follow the instruction below to accomplish the task.

i. Click "Configure" my job and add this configurations

ii. Click on build trigger to configure triggering the job from GitHub webhook.

![Screenshot showing the creation Jenkins build trigger](image/images/build-trigger.png)


iii. Create a github webhook using jenkins ip address and port


![Screenshot showing GitHub webhook configuration for Jenkins](image/images/github-webhook-connect-with-jenkins-ip.png)


**Instructions for Jenkins:**

  - Document the integration steps with the version control system.

  - Provide instructions for setting up webhooks. 

  ********************************************

  # 3. Jenkins Freestyle Jobs for Build and Unit Tests

  **Objective:** Create Jenkins Freestyle jobs for building a web application and running unit tests.

  **Steps:** 

  - Set up a Freestyle job for building the application.


### Creating a Freestyle Project

**Let's create my first build job**

i. From the dashboard menu on the left side, click on new item

![Screenshot showing Jenkins Freestyle project configuration](image/images/creating-freestyle-project.png)


ii. Create a freestyle project and name it "my-second-job"

![Screenshot showing Jenkins Freestyle project configuration](image/images/freestyle-project.png)

 **Instructions for Jenkins:**

- Document the configuration of Freestyle jobs.

********************************************

# 4.Jenkins Pipeline for Web Application**

**Objective:** Develop a Jenkins Pipeline for running a web application.


**Steps:**

- Create a Jenkins Pipeline script to run a web application.

### Writing Jenkins Pipeline Script

A Jenkins pipeline script refers to a script that defines and orchestrates the steps and stages of a continuous integration and continuous delivery (CI/CD) Pipeline. Jenkins Pipelines can be defined using either declarative or scripted syntax. Declarative syntax is a more structured and concise way to define pipelines. It uses a domain-specific language to describe the pipeline stages, steps, and other configurations while scripted syntax provides more flexibility and is suitable for complex scripting requirements.

Below is my pipeline script.

```
pipeline {
    agent any

    stages {
        stage('Connect To Github') {
            steps {
                    checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/sammyCHY/jenkins-scm.git']])
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t dockerfile .'
                }
            }
        }
        stage('Run Docker Container') {
            steps {
                script {
                    sh 'docker run -itd --name nginx -p 8081:80 dockerfile'
                }
            }
        }
    }
}
```
**Explanation of the script above**

The provided Jenkins Pipeline script defines a series of tags for a continuous integration and continuous delivery (CI/CD) process. Let's break down each stage:

Agent configuration:

```
agent any
```
Specifies that the pipeline can run on any available agent (an agent can either be a jenkins master or node). This means the pipeline is not tied to a specific node type.


- Stages:

```
stages {
   // Stages go here
}
```
Defines the various stages of the pipeline, each representing a phase in the software delivery process.

- **Stage 1: Connect To Github:**

```
stage('Connect To Github') {
   steps {
      checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/RidwanAz/jenkins-scm.git']])
   }
}
```
- This stage checks out the source code from a GitHub repository (https://github.com/sammyCHY/jenkins-scm.git).

- It specifies that the pipeline should use the `main branch`

```
- Stage 2: Build Docker Image:

stage('Build Docker Image') {
   steps {
      script {
         sh 'docker build -t dockerfile .'
      }
   }
}
```

- This stage builds a Docker image named 'dockerfile' using the source code obtained from the GitHub repository.

- The `docker build` command is executed using the shell (`sh`).


- **Stage 3: Run Docker Container:**

```
stage('Run Docker Container') {
   steps {
      script {
         sh 'docker run -itd --name nginx -p 8081:80 dockerfile'
      }
   }
}
```
- This stage runs a Docker container named 'nginx' in detached mode (`-itd`).

- The container is mapped to port 8081 on the host machine (`-p 8081:80`).

- The Docker image used is the one build in the previous stage (`dockerfile`)

**Instructions for Jenkins:**

- Provide the Pipeline script to run a web application.


**********************

# 5. Docker Image Creation and Registry Push

**Objective:** Automate the creation of Docker images for web application and push them to a container registry such as docker hub.

Steps:

# 1.Configure Jenkins to build Docker Images.

    Jenkins can automate the process of building and deploying Docker images. 

    The steps bellow will setup Jenkins for building Docker images.

    Pre-requisites

**Ensure that the following in the list below is installed and configured.**

-       Jenkins installed and running

![Screenshot showing the step of the pipeline job](image/images/my-pipeline-first-new-job.png)

 
![Screenshot showing the GitHub hook trigger selected](image/images/configure-trigger.png)


![Screenshot showing the pipeline script](image/images/pipeline-script.png)


-       Docker installed on the Jenkins Server

![Screenshot showing the Docker running on the Jenkins server](image/images/view-docker-installation.png)

-       Jenkins user has permission to run Docker commands

Jenkins may not have permission to use Docker by default, therefore, I need to add the `Jenkins` user to the `docker` group.

The command below needs to be run on the Jenkins Server.

`sudo usermod -aG docker jenkins`

`sudo systemctl restart docker`

`sudo systemctl restart jenkins`

To verify `Jenkins` can run Docker.

`sudo -u jenkins docker ps`

![Screenshot showing the Jenkins user permissions to run Docker](image/images/jenkins-user-permissions-to-run-docker.png)


-       Required Plugins installed (git, Pipeline, and Docker Pipeline)


# 2. Run a container using the built docker image

**Installing Docker**

    Before jenkins can run docker commands, I need to install docker on the same instance jenkins was installed. 

i. Create a file named docker.sh

ii. Open the file and paste the script below

```
sudo apt-get update -y
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update -y
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
sudo systemctl status docker
```

![Screenshot showing the dockerfile script](image/images/dockersh-file.png)

iii. Save and clone the file

iv. Make the file executable

```
sudo chmod u+x docker.sh
```

v. Execute the file

```
sudo ./docker.sh
```

 I have successfully installed docker.


# 3. Access the web application on my web browser

How to access the web application on my web browser after the installation of the docker image in the Jenkins server.

Now that I have docker installed on the same instance with jenkins, I need to create a `dockerfile` and also index.html file before I can run pipeline script. As I know, I cannot build a docker image without a dockerfile.

![Screenshot showing dockerfile configuration](image/images/dockerfile.png)

The screenshot below shows the `index.html` file for the sample web application.


![Screenshot showing HTML index file](image/images/index.htmlfile.png)


The created files both `Dockerfile` and `index.html` file on a local source code management(scm) platform.

![Screenshot showing HTML index file](image/images/dockerfile&htmlfile.png)

After pushing the files `Dockerfile` and `index.html` will trigger jenkins to automatically run new build for the Pipeline

Below is the build and the build output by clicking Console Output in a Jenkins Console.

![Screenshot showing the build trigger](image/images/final-build1.png)


![Screenshot showing Jenkins console build output](image/images/build-console-output1.png)


![Screenshot showing Jenkins console build output](image/images/build-console-output2.png)


![Screenshot showing Jenkins console build output](image/images/build-console-output3.png)



![Screenshot showing Jenkins console build output](image/images/build-console-output4.png)



![Screenshot showing Jenkins console build output](image/images/pipeline-overview.png)

# 4. Push Docker Images to a container registry.

To preview the sample page, allow the mapped application port in the EC2 security group from a trusted source CIDR. Avoid opening management or application ports to all IPv4 addresses unless the exercise explicitly requires a temporary public demo.

I can now access the content of index.html on my web browser.

```
http://jenkins-ip-address:8081
```


![Screenshot showing Jenkins console build output](image/images/web-application.png)


# Instruction for Jenkins:

  - Document Docker image creation within Jenkins.

  - Explain the process for running a container

  - Explain the setup for pushing images to a registry.

   