# Setting up Secure Authentication to AWS API

This training guide demonstrates AWS API authentication for a script that creates EC2 and S3 resources. Prefer an attached IAM role, IAM Identity Center, or short-lived web-identity credentials. The access-key steps below are retained for learning only; never commit or publish live credentials.

1. # Create an IAM Role: 
Begin by establishing an IAM role that encapsulates the permissions required for the operations our script will perform.

1. ### Navigate to the IAM Console

- Log in to the AWS Management Console.
- Go to the IAM (Identity and Access Management) service.

![Screenshot showing the IAM role created](image/images/IAM-dashboard-role.png)

2. ### Create the Role

1. ***Start the Role Creation:***

- In the IAM dashboard, click Roles on the sidebar and then click Create role.
Choose Trusted Entity:

![Screenshot showing the selection and creation of the role](image/images/create-role.png)

2. ### Choose Trusted Entity:

- Select the trusted entity that will assume the role.

![Screenshot showing the selection of the trusted entity for the role](image/images/create-role1.png)

- For AWS services like Lambda or EC2, choose AWS Service.

- For cross-account access, select Another AWS Account.

- For external applications, choose Web Identity.

3. Select a Use Case:

- For example, if this role is for EC2 instances, select EC2 and click Next.

![Screenshot showing the selection of the trusted entity for the role](image/images/create-role1.png)

3. ### Attach Policies for Permissions.

- Add Policies:
Attach the necessary policies to define the permissions for the role.


For this lab, a broad managed policy is shown only to illustrate policy attachment. Prefer a custom policy limited to the exact S3 actions and bucket resources required by the script.

![Screenshot showing the policy permissions attached role](image/images/roles-add-permission.png)


![Screenshot showing the policy permissions attached role](image/images/IAM-role-created.png)

![Screenshot showing the policy permissions attached role](image/images/role-created.png)


2. # Create an IAM Policy: 
Define only the EC2 and S3 actions and resource ARNs required by the script. The broad managed policies shown later are for a disposable training account and should not be reused for a real workload.

1. Policy JSON Document
Here's the JSON structure for the policy:

json
Copy code

`{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ec2:*",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "s3:*",
            "Resource": "*"
        }
    ]
}`

- Action: ec2:* and s3:* grant all possible actions for EC2 and S3 services.
Resource: The wildcard * allows access to all resources (e.g., all EC2 instances and S3 buckets). You can restrict this to specific resources if needed.

![Screenshot showing the specify policy of JSON](image/images/specify-policy-json.png)

2. ### Create the Policy via the AWS Management Console
Log in to the AWS Management Console.

- Navigate to the IAM service.
- Click on Policies in the left navigation pane.

![Screenshot showing the creation of policy](image/images/create-policy.png)


Click on the search box and typing in "AmazonEC2FullAccess" among the policy names.

![Screenshot showing the creation of policy](image/images/create-policy1.png)


- After the selection click on create policy to choose service.

![Screenshot showing the specify permission on policy](image/images/specify-permission-policy.png)

![Screenshot showing the specify permission on policy](image/images/specify-permission-policy1.png)


![Screenshot showing the specify permission on policy](image/images/specify-permission-policy2.png)


![Screenshot showing the specify permission on policy](image/images/resources-policy-all.png)

- After the selection then review and create interface displays to view the selected options.

![Screenshot showing the review and create policy](image/images/review-and-create-policy1.png)

- The policy created.


![Screenshot showing the review and create policy](image/images/policy-for-sammy-created.png)

3. ### Attach the Policy

Attach this policy to an IAM Role, User, or Group:
For an IAM Role (used by scripts or services), go to Roles, select the role, and attach this policy.

- For a User, go to Users, select the user, and attach the policy.

4. ### Create Policy via AWS CLI
Use the following commands:

3. # Create an IAM User: 
Instantiate an IAM user named automation_user. This user will serve as the primary entity our script uses to interact with AWS services.

***Steps:***

- Log in to the AWS Management Console.

- Navigate to the IAM service.

- In the left navigation pane, click Users.

![Screenshot showing the user in IAM console](image/images/create-user.png)

- Click the Add users button.

![Screenshot showing the add user in IAM console](image/images/create-user1.png)

- Enter automation_user in the User name field.

![Screenshot showing the user name "automation_user" in IAM console](image/images/create-user2.png)


![Screenshot showing the user tags description](image/images/access-key-tag.png)

- Set permission

![Screenshot showing the set permission](image/images/user-set-permission.png)

- After, the input and selection then review and create user.

![Screenshot showing the user review and create](image/images/user-review-and-create.png)


- Under Select AWS access type:

Creating an access key produces a long-lived Access Key ID and Secret Access Key. Prefer role-based credentials; if this demonstration requires a key, create it only in a disposable account, store it in a secret manager, and delete it when the exercise ends.

Click Next: Permissions.


4. # Assign the User to the IAM Role: 
An IAM user does not inherit a role's permissions simply by being linked to it. To use a role, configure its trust policy for the user and grant the user `sts:AssumeRole`; the script must then request and use temporary role credentials. This lab also shows direct policy attachment as a separate training pattern.

Update the Trust Policy of the IAM Role
Ensure the IAM role's trust policy allows the automation_user to assume the role.

- Go to the IAM Roles section in the AWS - - - Management Console.

- Choose the IAM role you created.

- Click on "Trust relationships" > "Edit trust policy".

- Update the trust policy to allow automation_user to assume the role:
json

![Screenshot showing the role user updated](image/images/role-user-updated.png)


![Screenshot showing the role user updated](image/images/roles-user-access-linked.png)

5. # Attach the IAM Policy to the User:
Choose one credential pattern for the exercise. With direct user permissions, attach the scoped policy to the dedicated training user. With role assumption, grant `sts:AssumeRole` and use the temporary session credentials instead of attaching the same broad permissions directly.

Log in to the AWS Management Console.

Navigate to IAM:
Go to Services > IAM.

Access the User:
In the IAM dashboard, click on Users in the left menu.
Select the automation_user from the list.

Attach the Policy:
On the user's summary page, go to the Permissions tab.
Click on Add permissions.
Select Attach policies directly.

Search for and attach either:
`AmazonEC2FullAccess` and `AmazonS3FullAccess` grant broad service permissions. Use them only in a disposable training account; for practical deployments, attach a custom policy limited to the required actions and resources.
Alternatively, attach a custom policy if you created one earlier.

Review and Confirm:
After selecting the policies, click on Next and then Add permissions to finalize.

6. # Create Programmatic Access Credentials:
 
 Long-lived IAM access keys are shown only for this legacy training exercise. Prefer role-based temporary credentials. Never include a real key in Git, a screenshot, or a README; if a key has been exposed, deactivate it and rotate it immediately.

![Screenshot showing the user access key](image/images/create-user-access-key.png)


![Screenshot showing the user access key](image/images/user-access-key1.png)


![Screenshot showing the user access key](image/images/user-access-key-created.png)


![Screenshot showing the user access key](image/images/user-access-key-created1.png)


***Installing and Configuring the AWS CLI***

After setting up my AWS account and creating the necessary IAM user and permissions, the next step involves installing the AWS Command Line Interface (CLI). The AWS CLI is a powerful tool that allows you to interact with AWS services directly from my terminal, enabing automation and simplification of AWS resources management.

**Downloading and Installing AWS CLI**

***On Linux***

1. Download the AWS CLI 

***On linux***

1. Download the AWS CLI version 2 installation file for Linux

`curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"`

2. Uzip the installer

`unzip awscliv2.zip`

3. Run the installer

sudo ./aws/install

***On Windows:***

1. ***Download the installer:***

Visit the [official AWS CLI version 2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions) download page and [download the MSI installer for windows.](c:\Users\DONKAMS\Downloads\AWSCLIV2 (1).msi)

2. ***Run the Installer:***

Execute the downloaded MSI installer and follow the on-screen instructions to complete the installation.

3. ***Verify Installation:***

Open the Command Prompt and type aws --version to ensure the CLI is installed correctly. You should see the version of the AWS CLI displayed.

On macOS:

1. In my browser, download the macOS pkg file

2. Run your download file and follow the on-screen instructions

The installer automatically creates a symlink at /usr/local/bin/aws that links to the main program in the installation folder I choosed.

3. Verify Installation:

In my terminal I have to type ***aws --version*** to check if the installation was successfull. I should see the AWS CLI version information.

Configuring the AWS CLI

Once the AWS CLI is installed, the next step is to configure it to use the ***access key ID** and  ***secret access key*** 
generated for my ***automation_user.*** This will authenticate my CLI (Command Line Interface) requests to the AWS API.

***Understanding APIs***

An application programming interface (API) defines how software systems exchange requests and responses. The AWS CLI and SDKs send authenticated requests to AWS service APIs; permissions determine which resource actions each request may perform.

***Configuring AWS CLI for access to AWS:***

Open my terminal or Command Prompt and enter.

`aws configure`

This command initiates the setup process for my AWS CLI installation.

**Enter Your Credentials:**

When prompted, enter the ***AWS Access Key ID*** and ***AWS Secret Access Key*** for the ***automation_user.*** Ensure these are kept secure and are not shared.

Next, specify the Default ***region*** name Default ***output*** format. The region should match the one I plan to deploy resources in, and a common output format is ***json***.

**Testing the Configuration:**

To verify that my AWS CLI is configured correctly and can communicate with AWS services, try running a basic command to list all the AWS regions:

`aws ec2 describe-regions --output table`

This command queries the EC2 service for a list of all regions and formats the output as a table. which makes it easy to read. You will receive a list of regions.

 ![Screenshot showing AWS CLI query for EC2 resources](image/images/user-configuration1.png)


 ![Screenshot showing AWS CLI query for EC2 resources](image/images/user-configuration2.png)


Now I'm ready to begin developing my shell script.

To submit this project, I have to simply document my understanding of AWS CLI, APIs, and authenticating to AWS API from the terminal. 






