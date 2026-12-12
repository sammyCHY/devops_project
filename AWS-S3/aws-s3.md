# AWS S3 Mini Project

This lab demonstrates Amazon S3 object storage through bucket creation, uploads, versioning, access controls, and lifecycle policies. It includes a public-object exercise; keep buckets private by default and use only non-sensitive sample data if public access is temporarily enabled.

# Project Goals:

- The exercise covers bucket configuration, object upload, versioning, access policies, and lifecycle rules. Public access is optional and should be enabled only for the isolated demonstration described below.

# Learning Outcomes:

By completing this lab, a learner should be able to:

- Create and configure S3 buckets using the AWS Management Console.

- Upload files and manage objects in an S3 bucket.

- Explain how versioning preserves multiple versions of an object and affects data recovery.

- Configure permissions to control access to S3 objects.

- Implement lifecycle policies to automate data management tasks and optimize storage costs.


# What is Amazon S3?

![Amazon S3 logo](image/images/amazon-s3.png)

- Amazon Simple Storage Service (Amazon S3) is AWS object storage. It stores data as objects in buckets within an AWS Region and supports access through the console, APIs, SDKs, and AWS CLI.

- Each S3 object contains data, metadata, and a key. Applications commonly use S3 to store files such as backups, media, static assets, and data-processing inputs.

- S3 is designed for high durability, but durability and availability depend on the selected storage class and service configuration. Configure encryption, access controls, versioning, and recovery protections to match the data's requirements.

- S3 access is controlled by AWS identity and resource policies, and requests still require an authorized path to the bucket. A bucket is private by default; do not make objects public unless a specific use case requires it.


# S3 Benefits

Amazon S3 offers a range of benefits that make it a top choice for storing and managing data in the cloud.

- Amazon S3 provides durable object storage, with durability and availability characteristics that depend on the selected storage class.
- S3 scales to store objects without customers provisioning storage capacity in advance.
- Access can be controlled through IAM and bucket policies; encryption options help protect stored data.
- Costs depend on storage class, requests, data transfer, and optional features. Review pricing and retention needs before storing production data.

# S3 Use Cases

### Backup and recovery
Store backup objects in S3 and design retention, versioning, and restore procedures to meet recovery requirements.

### Static assets
Store website assets such as images, stylesheets, and downloadable files. Public delivery requires an intentional access policy or a content-delivery setup.

### Media and application data
Applications can use S3 to store media, exports, and other objects. Store structured, transactional records in a suitable database rather than treating S3 as a relational database.

### Data analytics
S3 can serve as a data lake for analytics workloads when paired with appropriate cataloging, access, and lifecycle controls.

### Long-term retention
Lifecycle rules can transition or expire objects according to documented retention requirements. Confirm legal and recovery requirements before deleting data.

### Global content delivery
Amazon CloudFront can cache selected S3 content closer to users. Configure origin access and public access controls deliberately.

# s3 Core Concepts

### Buckets:

An S3 bucket is a container for objects. Bucket names must be unique within the AWS partition, and objects are identified by keys within that bucket.

### Objects:

An object is the data stored in a bucket, together with metadata and a unique key. S3 objects can be up to 5 TB; larger uploads require multipart upload.


![Screenshot showing objects stored in an Amazon S3 bucket](image/images/object-s3-bucket.png)

### Keys: 

A key uniquely identifies an object within a bucket. Prefixes can group related keys into folder-like views, although S3 stores objects in a flat key namespace.

### Storage Classes: 

S3 storage classes balance access frequency, retrieval time, resilience, and cost. Select a class based on the workload's access pattern and retention needs; review AWS documentation for current class names and trade-offs.

### Access Control:

Access can be managed with IAM policies and bucket policies. S3 Object Ownership can disable ACLs, which is the recommended starting point for many new buckets; enable ACLs only when a specific compatibility requirement calls for them.


### Durability and Availability: 

Amazon S3 Standard is designed for 99.999999999% (11 nines) durability. Durability is not the same as availability; availability targets vary by storage class and do not replace backups, versioning, or recovery planning.


### Data Transfer: 

S3 supports both inbound (upload) and outbound (download) data transfer. I can transfer data to and from S3 using various methods. including the AWS Management Console, CLI (Command Line Interface), SDKs (Software Development Kits), or third-party tools.


### Versioning:

S3 Versioning keeps multiple variants of an object in the same bucket. It helps recover from accidental overwrite or deletion, but does not prevent authorized deletion of versions and may increase storage costs.

**Note**

### Storage Class:

A storage class in Amazon S3 is like a category or type of storage option for the data. Each storage class has its own set of characteristics, such as cost, durability, and availability, that determine how my data is stored and managed in the cloud. I can choose the storage class that best fits my nees based of factors like how frequently I Access my data, how quickly I ned it, and how much I'M willing to pay for storage


### AWS Management Console:

It's a website where I can manage all the AWS services using a point-and-click iterface. I can do things like starting virtual servers, storing files, and setting up security rules, all without needing to write any code.


### CLI (Command Line Interface):

This is the tools that lets someone control AWS services using text commands typed into a terminal or command prompt.
It's handy for automating tasks and scripting repetitive actions.

### SDKs (Software Development Kits): 

AWS SDKs provide libraries and examples that let applications call AWS services from languages such as Java, Python, and JavaScript.


# What is S3 Versioning?

Imagine I'm working on a big project and I accidentally delete an important file. But wait, with S3 Versioning, it's like having a magic undo button.

- When versioning is enabled, an overwrite creates a new object version and a delete request typically adds a delete marker. Previous versions can be restored while they remain retained. Lifecycle rules and permissions still affect retention, so versioning is not a substitute for a backup strategy.

- Versioning can support recovery from accidental changes, but it does not by itself protect against every malicious or operational failure. Pair it with least-privilege permissions, retention controls, and tested recovery procedures.


- The lab creates a bucket, uploads a sample object, enables versioning, configures a narrowly scoped public-read demonstration, and adds a lifecycle rule. Use a disposable bucket and non-sensitive content for the public-access portion, then remove the public policy and restore Block Public Access when finished.



## Create an Amazon S3 bucket

1. First, navigate to the search bar on the AWS console.

a) Search for "S3"


![Screenshot showing Amazon S3 service search in the AWS console](image/images/search-for-s3.png)

2. After clicking on S3 in the search results, I'II be directed to the S3 page.

a) From there, locate and click on the "Create bucket" button.


![Screenshot showing Amazon S3 bucket creation](image/images/create-bucket.png)


3. Let's proceed with creating a new bucket. Please provide a unique name for the bucket,ensuring it's distinct from any existing bucket names

a) Select "ACL Disabled" for object ownership.

b) Ensure to check the "Block all public access" option.

c) Additionally, leave Bucket Versioning disabled.

d) Proceed with the default settings.

e) Once done, click on the "Create bucket" button to finalize the creation process.


![Screenshot showing Amazon S3 bucket name configuration](image/images/bucket-name.png)


![Screenshot showing Amazon S3 bucket ACL settings](image/images/ACLs-disabled.png)


![Screenshot showing Amazon S3 bucket creation](image/images/create-bucket.png)

![Screenshot showing Amazon S3 bucket versioning disabled](image/images/bucket-versioning-disabled.png)

![Screenshot showing default Amazon S3 bucket settings](image/images/default-encryption.png)


![Screenshot showing Amazon S3 bucket creation](image/images/create-bucket-final.png)

**Note -** or Access Control List, is like a set of rules that decides who can access the stuff in Amazon s3. I can use ACL to grant access to the bucket and files for specific AWS accounts or predefined groups of users. It's a way to control who gets to see or mess with the data in the cloud.


![Screenshot showing the S3 access control list flow](image/images/ACL-flows.png)


 Note If anyone encounter this kind of error message below, then, consider changing the name and then proceed again.

 
![Screenshot showing Amazon S3 bucket name validation error](image/images/bucket-already-exist.png)

![Screenshot showing Amazon S3 bucket name validation error](image/images/bucket-already-exist2.png)

For further details on naming conventions, Please refer to the documentation 

[bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html )

My bucket has been successfully created, and currently, there are no objects stored within it.

![Screenshot showing the newly created Amazon S3 bucket](image/images/bucket-created.png)
 
## Now, Let's move on to the second part, where I'll upload an object into the bucket name: "my-first-s3-bucket-7742".


1. Let me create a file on my laptop with some data. I will write "welcome to AWS world" and save the file

![Screenshot showing a sample object containing the text “Welcome to AWS”](image/images/aws-world.png)


2. Next, click on the "Upload" button.


![Screenshot showing a file being uploaded to the Amazon S3 bucket](image/images/upload-button.png)


3. Click on "Add file" and select the already created file.

a) Once selected click open.

 ![Screenshot showing a file being selected for upload to the Amazon S3 bucket](image/images/add-file.png)

4. Then, I will have to seeing the file being added.

a) Finally, click "Upload" to complete the process.


![Screenshot showing Amazon S3 object listed in the bucket](image/images/uploaded-file.png)


![Screenshot showing successful Amazon S3 object upload](image/images/upload-successful.png)

Congratulations! You have successfully uploaded your object (file) to the S3 bucket (folder).

### Let's move on to the next step, which involves enabling versioning.

1. In the bucket's Properties section on the right side, you will notice that bucket versioning is currently diabled.


![Screenshot showing S3 bucket versioning enabled](image/images/enabled-versioning.png)

So now, I will enable it.

2. Click on edit.

![Screenshot showing S3 bucket versioning edit settings](image/images/enabled-versioning-edit.png)

3. Select "Enabled"

a) Then click on "save changes" to enable versioning for the bucket.

![Screenshot showing Amazon S3 bucket versioning enabled](image/images/bucket-versioning-enabled.png)


4. Now, If I modify the content of the file and upload it again, I will create a new version of the file

 
 ![Screenshot showing Amazon S3 object modification](image/images/modify-file.png)


a) By clicking on "Show versions" I will be able to see all the versions of the file I ve' uploaded.

 ![Screenshot showing Amazon S3 object version history](image/images/show-versioning.png)

b) Now, whenever I make changes to the file and upload it again to the same bucket, it will continue creating versions of that file for future reference.


**If I want to view the content of both versions, let's proceed to our steps, which involves setting permissions**

1. Now, in the permissions section of the bucket, I will notice that "Block all public access" is enabled.
 
a) Click on the "Edit" to make changes.

![Screenshot showing Amazon S3 bucket permissions settings](image/images/permission-section-of -the-bucket.png)

2. Now, uncheck the "Block all public access" option.

a) Then click on "save changes"


![Screenshot showing Amazon S3 Block Public Access option cleared](image/images/unchecked-block-all-public-access.png)


![Screenshot showing confirmation prompt for changing S3 public-access settings](image/images/confirm.png)

b) Now, Type "confirm" and click on "Confirm".

This step removes a bucket-level public-access safeguard. Continue only in a disposable training bucket containing non-sensitive sample data. After verifying the public-object example, delete the public bucket policy and re-enable Block Public Access.

![Screenshot showing Amazon S3 Block Public Access settings after the change](image/images/block-all-public-access.final.png)


3. For this isolated demonstration, create a bucket policy that grants only the required read action to the sample object. Use a non-sensitive test file, verify the policy resource is limited to that object, and remove the policy when the exercise is complete.


![Screenshot showing Amazon S3 bucket policy](image/images/bucket-policy.png)


4. Now, click on the "Policy generator"

![Screenshot showing Amazon S3 bucket policy editor](image/images/edit-bucket-policy.png)

5. Now, select the "Type of policy" as "S3 Bucket Policy"

a) Set the "Effect" to "Allow"

b) For this isolated public-object demonstration only, set the principal to `*`. This makes the selected object readable by anyone who can reach the bucket endpoint. Keep the resource restricted to the sample object and remove the policy immediately after testing.

c) Choose the action "Get object" and "Get object version"

d) In the field of Amazon Resource Name (ARN), type the ARN of your bucket and add by "/*" after the ARN. Then,

e) Click on Add "statement".

**So Actual ARN is -**

arn:aws:s3:::my-first-s3-bucket-7742

**And we need to add**


arn:aws:s3:::my-first-s3-bucket-7742/*


![Screenshot showing AWS Policy Generator](image/images/aws-policy-generator.png)


f) Copy the ARN from here.


![Screenshot showing Amazon Resource Name (ARN) selection](image/images/copy-ARN.png)


**Note:** An Amazon Resource Name (ARN) uniquely identifies an AWS resource. An S3 bucket ARN identifies the bucket; an object ARN appends the object key, such as `arn:aws:s3:::<BUCKET_NAME>/<OBJECT_KEY>`.

6. Now click on "generate policy"

![Screenshot showing S3 bucket policy generation](image/images/get-object&get-object-version.png)


![Screenshot showing S3 bucket policy generation](image/images/get-object&get-object-version1.png)


![Screenshot showing S3 bucket policy generation](image/images/get-object&get-object-version2.png)


a) Now, copy this and click on "close"

![Screenshot showing generated S3 bucket policy JSON](image/images/policy-jason-document.png)


![Screenshot showing generated S3 bucket policy JSON](image/images/policy-jason-document1.png)


- "***Id:"Policy1729680772300"***: This line specifies the unique identifier for the policy. The ID is used for reference and be helpful for managing policies within AWS.

- "***Version":"2012-10-17":*** This line indicate the version of the policy language being used. In this case, It's using version "2012-10-17" of the policy language.

- ***"Statement":[...]:*** This line begins the definition of the policy's statements. Policies can have multiple statements, each defining a set of permissions.

 - ***"Sid":"Stmt1729680602683"***: This line assigns a unique identifier to the statement. Similar to the policy ID, the statement Id is used for reference and management purposes.

- ***"Action":["s3:GetObject","s3:GetObjectVersion"]***: This line specifies the actions allowed by this policy. In this case, it allows the s3:GetObject and s3:GetObjectVersion actions, which are used to retrieved objects and object versions from an S3 bucket.


***"Effect":"Allow"***: This lines specifies the effect of the statement, which can be either "Allow" or "Deny" Here, it indicates that the actions specified in the Action field are allowed.


***`"Resource": "arn:aws:s3:::my-first-s3-bucket-7742/*"`***: This resource pattern applies the statement to objects in the named bucket. The `*` matches object keys; it does not grant access to the bucket-level listing action.


***`"Principal": "*"`***: In this bucket policy, the wildcard principal makes the statement public. Anyone who can reach the object URL may read a matching object if no other control blocks the request. Use this only for the isolated, non-sensitive lab object and remove it immediately after testing.


![Screenshot showing generated bucket policy JSON](image/images/policy-json-close.png)


b) Navigate to the bucket policy tab.

c) Paste the policy I've created using the Policy Generator.

7. Click on "Save changes"


![Screenshot showing generated policy pasted into the Amazon S3 bucket policy editor](image/images/paste-policy-generator.png)

8. Now, click on this version of your file.

![Screenshot showing Amazon S3 object version](image/images/version-file.png)


9. Click on the object URL


![Screenshot showing Amazon S3 object URL](image/images/object-url.png)


Here, You will see the previous data

![Screenshot showing previous version of the Amazon S3 object](image/images/previous-data.png)


If we click to the latest version

![Screenshot showing latest version of the Amazon S3 object](image/images/latest-version.png)


And click on the object URL

![Screenshot showing Amazon S3 object URL](image/images/object-url2.png)

You will get the latest data.

![Screenshot showing latest version of the Amazon S3 object content](image/images/latest-data.png)


**Now, let's proceed to the next step, which involves creating lifecycle policies**.

1. For this, navigate to the management section of the bucket.

a) click on "Add lifecycle rule".


![Screenshot showing Amazon S3 lifecycle management settings](image/images/bucket-management-lifecycle-rule.png)


2. Give the specifications, and click to create rule.


![Screenshot showing Amazon S3 lifecycle rule configuration](image/images/create-lifecycle-rule.png)


![Screenshot showing Amazon S3 lifecycle rule actions](image/images/life-cycle-rule-action.png)


The lifecycle rule is now listed in the bucket's lifecycle configuration.

![Screenshot showing the Amazon S3 lifecycle rule after creation](image/images/life-cycle-policy-created-successfully.png)


This lifecycle rule transitions matching objects to S3 Standard-IA after 30 days. Standard-IA can reduce storage costs for infrequently accessed data, but retrieval requests and minimum storage-duration charges may apply. Confirm that the storage class and retention period fit the data before applying the rule.


For more information, see the AWS documentation for [S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) and [managing the S3 storage lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html).


# Project Reflection:

- Practised creating buckets, uploading objects, and configuring versioning and lifecycle rules.
- Reviewed how IAM and bucket policies control access to S3 resources.
- Compared storage options and considered retrieval costs and retention requirements.
- Used public access only as a temporary exercise with non-sensitive sample data.






