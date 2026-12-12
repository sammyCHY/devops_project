# AWS Identity and Access Management

This hands-on lab introduces the AWS IAM building blocks used to manage access: users, groups, roles, and policies. The exercises create users and groups, define permissions, and attach policies to identities. Treat broad-access policies as demonstrations only; real environments should use least privilege and temporary role credentials.

## Project Goals

- Understand AWS Identity and Access Management (IAM) principles and component.

- Learn to create and manage IAM policies for regulating access to AWS resources securely.

- Apply IAM concepts practically to control access within AWS environments.

- Explore best practices for IAM implementation and security in AWS.

## Learning Outcomes:

- Recognize IAM components like users, roles, policies, and groups.

- Create and manage IAM policies to define permissions for users and roles.

- Set up IAM users, groups and roles to control access to AWS services. 

- Understand IAM  best practices for maintaining security and managing access to AWS resources.

## What is IAM?

AWS Identity and Access Management (IAM) controls authentication and authorization for an AWS account. IAM policies define which actions are allowed on which resources. Users represent identities with long-term credentials; roles are assumed by trusted users or services and provide temporary credentials.

**AWS resources** are the services and components in an AWS account, such as compute, storage, databases, and networking resources.

## What is IAM user?

- IAM users represent identities in an AWS account. They can have console or programmatic credentials, but workloads and people should generally use federated access or assumed roles with short-lived credentials when possible.

- Assign each identity only the permissions required for its tasks. Prefer temporary credentials and role-based access for workloads rather than long-lived access keys.

## What is IAM Role?

- An IAM role is an identity with a permissions policy and a trust policy. A trusted user, service, or identity provider assumes the role and receives temporary credentials to perform the permitted actions.

- For example, a deployment role can allow a CI/CD service to update only the application resources it manages. Avoid broad administrator permissions except for tightly controlled administrative tasks.

## What is IAM Policy?

- An IAM policy is a JSON document that specifies allowed or denied actions, resources, and optional conditions. Policies can be attached to users, groups, or roles to define the permissions they receive. 

- For example, a read-only policy can allow users to view selected resources without changing them. The effective permissions depend on all applicable identity-based and resource-based policies.

- IAM policies define which actions an identity may perform on specified AWS resources. Review policies for least privilege, test them in a non-production account, and avoid granting permissions that are broader than the lab requires.

## What is IAM Group?

- An IAM group is a collection of IAM users. Attaching a policy to a group grants its permissions to each group member; groups cannot contain roles or other groups.

- Groups simplify permission management for users with similar responsibilities. For example, a development group can receive the shared permissions required by its members.

- For example, add developers who need the same approved access to a **Developers** group and attach the relevant policy to that group. Review membership and permissions regularly as responsibilities change. 

# Best Practices:

- Give only the permissions needed: Don't give more access than necessary.

- Prefer federation and assumed roles with short-lived credentials for people and workloads. Avoid long-lived IAM user access keys where possible.

- Review roles regularly: Remove unused roles to keep things tidy and secure.

- Add extra security with MFA: Use Multi-Factor Authentication for extra protection.

- Review AWS managed policies before attaching them; choose or create a policy that grants only the permissions required.

- Keep policies simple: Make separate policies for different tasks.

- Record and review permission changes so access decisions can be audited.

- Test policies before using them: Make sure they work the way you want them to before applying them to real stuff.

- Use descriptive names: Choose clear and descriptive names for IAM groups to facilitate understanding and management.

- Enforce strong password policies: Encourage users to create strong passwords and implement expiration and complexity requirements.

**Users and roles:** An IAM user is a long-lived identity that can have console or programmatic credentials. An IAM role is assumed by a trusted identity or service and provides temporary credentials for the role's permissions. Avoid long-lived access keys for routine workloads; use federated access or roles where possible.


## Practical exercise

1. For this demonstration, use fictional sample identities named Eric, Jack, and Ade to practise assigning AWS permissions.

2. The lab has two parts. The first creates a policy with broad EC2 permissions and attaches it to Eric's user. This is a training example; use least-privilege permissions for any real workload.


3. In the second part, the lab creates a group for Jack and Ade and attaches a policy covering EC2 and S3. This broad policy is included for demonstration only; use scoped actions and resources in real environments.

# Part-1

1. Navigate to the AWS Management Console.

a) use the search bar to locate the Identity and Access Management (IAM) service.)

![Screenshot showing AWS Management Console](image/images/aws-management-console.png)

2. Now, on the IAM dashboard, navigate to the left sidebar and click on "policies."

a) From there, search for "EC2" and select "AmazonEC2Access" from the list of policies.
b) Proceed by clicking on "Create policy" to initiate the policy creation process.

![Screenshot showing Amazon EC2 access policy](image/images/amazone-c2-fullaccess.png)

3. Now, select all EC2 actions.

![Screenshot showing selected EC2 actions in the IAM policy editor](image/images/all-ec2-action.png)


4. Tick "All resources" and click "Next"


![Screenshot showing all resources selected in the IAM policy editor](image/images/all-resources.png)


5. Now click on create policy.

![Screenshot showing the newly created IAM policy in the policy list](image/images/policy-created.png)


The following screenshot shows the policy created for Eric.

![Screenshot showing the EC2 policy configured for Eric](image/images/policy-created-eric.png)

6. Now, proceed to the "Users" section, and select the option to "Create User"

![Screenshot showing IAM user creation form](image/images/users-section.png)

7. Enter the desired username for the user.

a) Then select the option "Provide user access to the AWS Management Console" if access to the web-based console interface is required.

b) Proceed to set up a password for the user.

c) check the box "Users must creat a new password at next sign-in" if allowing users to change their password upon first sign-in is preferred.

![Screenshot showing Eric's IAM user setup](image/images/user-eric.png)

8. Select "Attach policy directly" and navigate to "Filter customer managed policies."

a) Choose the policy I have created named "Policy_for_eric."

b) Then I have to proceed by clicking "Next."

Note- AWS Policies -

- Manage Policies: Made by AWS, used by many.

- Customer Managed Policies: You make and manage them.

- Inline Policies: Made for one specific thing.

For further details, refer to [IAM policies and permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)

9. Next, click on "Create User"

![Screenshot showing Eric's IAM user setup](image/images/create-user.png)

10. Store any generated credentials in an approved password manager or secret store. Never add credentials to this repository.

a) Click on "Return to user list"

![Screenshot showing IAM user list after creation](image/images/return-to-user-list.png)

- The lab creates Eric's IAM user and attaches a broad EC2 policy for demonstration. Replace it with a least-privilege policy before using this pattern outside a disposable training account.

### Now let's come to Part-2

1. On the "User Group" section, enter a name for the group.

a) click on "Create User Group"

b) Then, proceed to the "Users" section.

![Screenshot showing IAM user group](image/images/user-group1.png)



![Screenshot showing IAM user group](image/images/user-group2.png)


- This is the user I've created.

- c) Now, let's proceed to the "Users" section

![Screenshot showing IAM user list](image/images/users-section-development-team.png)

2. Now, let's create a user named Jack.

![Screenshot showing Jack's IAM user setup](image/images/create-user-jack.png)

3. In the "Permissions" options, select "Add user to group"

a) Then, in the "User groups" section,

b) choose the group you created named "development-team,"

c) Click "Next"


![Screenshot showing IAM user group assignment](image/images/add-user-to-group.png)

4. Now, click on create user


![Screenshot showing Jack's IAM user setup](image/images/review-and-create-new-user.png)

Repeat the user-creation steps for Ade and add him to the **Development team** group.

![Screenshot showing Ade IAM user added to the development team group](image/images/ade-user.png)

![Screenshot showing Ade's IAM permissions setup](image/images/ade-user-set-permission.png)

![Screenshot showing IAM user permissions review before creation](image/images/ade-review-and-create.png)

5. Open **Policies** and select **Create policy** to define the permissions for the training example.

![Screenshot showing IAM policy creation](image/images/create-policy.png)

6. Choose the two services, EC2 and S3,from the available options.


![Screenshot showing EC2 and S3 service selection](image/images/services-ec2.png)


![Screenshot showing EC2 and S3 service selection](image/images/services-s3.png)

7. Enter the desired policy name and proceed to click on the "Create Policy" button.

![Screenshot showing IAM policy creation](image/images/create-policy-ec2-s3.png)

8. Navigate to the "Users group" section and select the "Development-team" group


![Screenshot showing IAM user group and development team group](image/images/user-group-development-team.png)

9. Proceed to the "Permissions" section and add the necessary permissions.


![Screenshot showing IAM permissions configuration](image/images/development-team-permission.png)

10. Click on attach policy


![Screenshot showing attach policy action in the IAM console](image/images/attach-policy.png)


11. Select "customer managed policy" as the policy type

a) Then choose the "development-policy" earlier created.

b) Click "Attach policy"

![Screenshot showing IAM policy attachment](image/images/Attach-permission-policy-to-development-team.png)

The policy is now attached to the group, granting full permission to ec2 and s3 for the group's users.

![Screenshot showing EC2 and S3 permissions in the IAM policy](image/images/final-full-permission-to-ec2&s3.png)


## Project reflection

- Practised creating IAM users and groups and attaching permission policies.
- Compared IAM users with assumed roles and temporary credentials.
- Reviewed how policy scope affects the resources and actions an identity can access.
- Identified broad EC2 and S3 permissions as lab examples that should be replaced with least-privilege policies in real environments.

