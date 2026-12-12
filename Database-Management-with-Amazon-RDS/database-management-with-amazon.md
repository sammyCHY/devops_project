# Database Management with Amazon RDS

This lab introduces relational database concepts and Amazon RDS through a MySQL database exercise. It covers instance configuration, network access, and client connections from an EC2 host. Keep the database private and allow port 3306 only from the security group that needs access.

Prerequisites include a basic understanding of AWS accounts, VPC networking, EC2 instances, and relational database terminology.

# Project Goals:

- Help GatoGrowFast manage its expanding data needs with a reliable database solution.

- Teach participants how to set up and manage databases using Amazon RDS.

- Enable users to handle client data and project information effectively.


# Learning Outcomes:

- Learn to create and set up databases using Amazon RDS.

- Understand the importance of managing client data and project details.

-Gain practical skills in using the AWS Management Console for database setup.

- Learn about database security and user access control.

- Practice troubleshooting and optimizing database performance.

**Fictional training scenario:** GatoGrowFast is a sample company used to frame a database exercise. The requirements are illustrative and do not describe work performed for an employer or client.

# Requirements:

Client Data Management:

- Store detailed information about clients, such as their names, contact info, and service history.

- Make sure this data is easy to access for client support, marketing and sales analysis.


# Project Catalog:

- Maintain a comprehensive list of projects with descriptions,

- Ensure that project information can be easily updated and managed to keep tha catalog accurate and up-to-date.

**What is a database?**

A database stores structured information so applications can create, retrieve, update, and delete records. Relational databases organize related data into tables and use a query language such as SQL to work with it.


**What is database management?**

![Database management illustration](image/images/database-management.png)


Database management includes provisioning and configuring database systems, controlling access, protecting data, monitoring performance, and planning backups and recovery.


![Database management illustration](image/images/database-management-system.png)


A database management system (DBMS) is software that defines, stores, queries, and administers data. A relational DBMS such as MySQL manages tables, constraints, transactions, users, and SQL queries.


Amazon Relational Database Service (Amazon RDS) is a managed AWS service for supported relational database engines. AWS handles many administrative tasks, while customers remain responsible for data, access, configuration, and appropriate backups.


![Screenshot showing the Amazon RDS service](image/images/amazon-rds.png)


A relational database management system (RDBMS) stores data in related tables and supports relationships, constraints, and transactions. SQL is commonly used to define, query, and update relational data. Access control is configured separately through database users, privileges, and network controls.

**Difference between a Database management system (DBMS) and Database Management System (RDBMS)?**

A DBMS is software for creating, storing, querying, and administering data. An RDBMS is a type of DBMS that organizes data in relational tables and supports relationships and constraints. The terms describe related concepts rather than separate manual and automated approaches.

Let's come to the practical part,

1. Navigate to the search bar on the AWS console.

a) Input "RDS" to locate the RDS service. Once found, click on the RDS option to proceed.


![Screenshot showing the RDS](image/images/rds.png)

2. Navigate to the left sidebar and select the "Databases" section.

a) Click on "Create Database" to proceed.


![Screenshot showing the RDS databases](image/images/rds-databases.png)

3. Select "Standard create" as the database creation method.


![Screenshot showing Amazon RDS database creation settings](image/images/create-database.png)


a) Choose the MYSQL engine.


![Screenshot showing MySQL database engine selection](image/images/mysql.png)


**Note-** MySQ, PostgreSQL, Amazon Aurora etc. are like digital assistants for organizing my data. They help me store and manage information in a organized way, kind of like keeping my files neat and tidy in a virtual filing cabinet. You can create different categories for my data, like lists of names or numbers, and easily find what I need when I need it.

Relational database management systems store structured data in tables with rows and columns. They support schemas, queries, constraints, and transactions that help applications work with related records consistently.

b) Select the latest engine version or any preferred version.

c) Choose a free tier template.


![Screenshot showing Amazon RDS engine version selection](image/images/engine-version.png)

d) Then, specify the DB instance name.

Settings

![Screenshot showing the DB instance identifier](image/images/db-instance-identifier.png)


e) Select a master username for my database.

f) Choose "Credentials management" as "Self-managed."

g) Enter the master password for the database and confirm it by re-entering it in the "Confirm master password" field.


![Screenshot showing the credential settings](image/images/credential-setting.png)

Store database credentials in a password manager or managed secret store. Do not save passwords in plaintext notes, source files, screenshots, or Git.

h) Choose DB instance class as db.t3.micro.


![Screenshot showing the instance configuration](image/images/instance-configuration.png)


i) Please maintain the default settings for the other configurations.


![Screenshot showing the storage](image/images/storage.png)


j) Choose the VPC I have created in the [Previous project](./AWS VPC mini project.md)


![Screenshot showing the vpc compute resource connectivity](image/images/compute-resource-connectivity.png)

k) Keep **Public access** set to **No** unless the lab has a specific, temporary reason to make the database reachable from outside its VPC. If public access is enabled for a disposable exercise, restrict its security group to a trusted `/32` source and disable public access immediately afterward.

i) Select the option "VPC security group (firewall)" as "Choose existing".

m) Then, I have to choose pre-created security group in the "Existing VPC security groups" section.


![Screenshot showing the storage](image/images/db-subnet-group.png)

**Note-** Ensure that my security group attached to database permits inbound traffic on port 3306.

If the security group needs a rule, allow MySQL/Aurora TCP port 3306 only from the application or client security group that requires database access. Do not use `0.0.0.0/0` for database ingress.

n) I can choose any of the availability zones. Here, I have selected "us-east-2a"



![Screenshot showing the availability zone configuration](image/images/availability-zone.png)


I can leave the other settings as default.


![Screenshot showing the tags](image/images/tags.png)

o) Proceed by selecting the optional labeled "Create database" to initiate the creation process.

![Screenshot showing the Amazon RDS database creation process](image/images/create-database-final.png)

Database creation may take several minutes. Refresh the database list periodically to check its status; the screenshot below shows the resulting database entries.


![Screenshot showing the databases created](image/images/databases-created.png)

Now, I can observe that the database is available for use, when creating the db, it will first show creating then click refresh sign after some few minutes of creation then, you will "Available"


Troubleshoot the specific error before retrying. Changing the password is appropriate only when the error indicates a credential problem; verify the DB configuration and account permissions for other failure types.

For more clarity about Naming constraints I can go through the Naming constraints in Amazon RDS

[Naming constraints in Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Limits.html)

4. Proceed by clicking on my database, labeled "my-rds-database."


![Screenshot showing the my RDS database](image/images/my-rds-database.png)


5. Now scroll down and on the right side, I will find an endpoint. Copy this endpoint.


![Screenshot showing the end point and port connection link](image/images/endpoint&port.png)

Record the endpoint and username in a secure password manager or secret store. Keep the password out of the repository and rotate it if it was exposed.


![Screenshot showing the endpoint link, username and password](image/images/endpoint-link.png)

I have already created an EC2 instance with an Amazon Linux.


![Screenshot showing the instance created for RDS connectivity](image/images/instance-for-rds.png)


After connecting to the instance, execute the following commands: 

`sudo yum update -y`

`sudo yum install wget -y`

`wget --version`

`sudo wget https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm`


![Screenshot showing the instance created for RDS connectivity](image/images/sudo-wget-https.png)


`sudo yum localinstall mysql57-community-release-el7-11.noarch.rpm`


![Screenshot showing the sudo yum localinstall](image/images/sudo-yum-localinstall.png)


![Screenshot showing the sudo yum localinstall](image/images/sudo-yum-localinstall2.png)


**Note-**Whenever prompted, please input "yes" or "no," and type "y" for "yes."

`rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022`

`sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022`


systemctl start mysqld.service systemctl enable mysql.service

systemctl status mysqld.service

![Screenshot showing the sudo rpm](image/images/sudo-rpm.png)

`sudo yum install mysql`
 
![Screenshot showing the sudo yum install MySQL client](image/images/sudo-yum-install-mysql1.png)

![Screenshot showing the sudo yum install MySQL client](image/images/sudo-yum-install-mysql2.png)


![Screenshot showing the sudo yum install MySQL client](image/images/sudo-yum-install-mysql3.png)


**Please note** that you can press "q" to quit here after running the status command.

Now, for connecting my RDS to ec2 instance,

`mysql --host <RDS_ENDPOINT> --port 3306 --user <DB_USERNAME> --password`

The client prompts for the password. Avoid placing passwords directly in shell commands, where they may be stored in history or process listings.

In this process, I'm executing commands tailored to our specific database configuration. I have to ensure that I adjust the values to align with my database setup.

` mysql -h myrdsdatabase-1.c1ow86siau2t.us-east-2.rds.amazonaws.com -P 3306 -u admin -p`

**Note:** Ensure that you follow the write up above to get to the database of the rds

![Screenshot showing the MySQL database RDS](image/images/database-rds1.png)

![Screenshot showing the MySQL database RDS](image/images/database-rds2.png)

If you want to review all databases, run:

`show databases;`

`use mysql;`

`show tables;`


![Screenshot showing the "show databases;"](image/images/show-databases.png)


![Screenshot showing the "use MySQL;"](image/images/use-mysql.png)


![Screenshot showing the "show tables;"](image/images/show-tables1.png)


![Screenshot showing the "show tables;"](image/images/show-tables2.png)


![Screenshot showing the "show tables;"](image/images/show-tables3.png)

I have successfully set up my database and connected it to my EC2 instances. Plus, I ve effortlessly accessed and explored the database tables. Great job on reaching this important milestone!

**Summary:** By using Amazon RDS with MYSQL, sammychy can handle its growing data needs efficiently. This solution provides the scalability, security and reliability required to support the company's expansion, allowing sammychy to focus on delivering excellent IT services to its clients.

**Project Reflection:**

This project highlighted the importance of a reliable database system for companies like sammychy as they expand. participants got practical experience setting up databases using Amazon RDS. They understood how crucial it is to handle client data and projects well. Overall, it was a valuable learning experience, giving participants essential skills in managing databases effectively.