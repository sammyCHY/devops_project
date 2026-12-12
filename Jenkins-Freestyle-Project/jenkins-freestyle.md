# Jenkins Freestyle Project

### Jenkins Job

In Jenkins, a job is a unit of work or a task that can be executed by the jenkins automation server.

A Jenkins job represents a specific task or set a tasks that needs to be performed as part of a build or deployment process. Jobs in Jenkins are created to automate the execution of various steps such as compiling code, running tests, packaging applications, and deploying them to servers. Each Jenkins job is configured with a series of build steps, Post-build actions, and other settings that define how the job should be executed.

Creating a Freestyle Project

Let's create our first build job

i. From the dashboard menu on the left side, click on new item.

![Screenshot showing the Jenkins console](image/images/jenkins-console.png)

ii. Create a freestyle project and name it "my-first-job"

![Screenshot showing the creation of a "freestyle project"](image/images/jenkins-dashboard1.png)



### Connecting Jenkins To Our Source Code Management.

**Now that I have created a freestyle project, let connect jenkins with github.**


i. Creating a new github repository called jenkins-scm with a README.md file



![Screenshot showing the connection of Jenkins to Jenkins-scm in the GitHub source code management console](image/images/jenkins-to-jenkins-scm.png)


iii. Save configuration and run "build now" to connect jenkins to our repository

![Screenshot showing the connection of Jenkins to repository](image/images/connect-jenkins-to-repository.png)

I have successfully connected jenkins with my github repository (jenkins-scm)


Configuring Build Trigger

AS an engineer, I need to be able to automate things and make our work easier in possible ways. I have connected `jenkins` to `jenkins-scm`, but I cannot run a new build with clicking on `Build Now`. To eliminate this, I need to configure a build trigger to our jenkins job. With this, jenkins will run a new build anytime a change is made to our github repository.


i. Click "Configure" my job and add this configurations


ii. Click on build trigger to configure triggering the job from GitHub webhook.  


![Screenshot showing the configure Jenkins build trigger](image/images/jenkins-configure-build-trigger.png)


iii. Create a github webhook using jenkins ip address and port


![Screenshot showing the configure webhook using Jenkins IP address and port](image/images/jenkins-webhook.png)


Now, go ahead and make some changes in any file in my GitHub repository (e.g. README.MD file) and push the changes to the master branch.

You will see that a new build has been launched automatically (by webhook).