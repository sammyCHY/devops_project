# Implementing Wordpress Website with LVM Storage Management.
This training project documents a WordPress lab on Ubuntu EC2 with Linux Logical Volume Manager (LVM) storage. It covers disk preparation, volume creation, web-tier setup, and connection to a separate MySQL database server. The guide describes a learning exercise, not a production service. 

### Understanding 3 Tier Architecture 

**Web solution with Wordpress**

The exercise prepares storage on separate Linux servers for a basic WordPress web tier and MySQL database tier.

### Project 6 consist of two parts:

- Configure storage subsystem for web and Database servers based on Linux OS. The focus of this parts is to display a practical experience of working with disks, partitions and volumes in Linux.

- Install Wordpress and connect it to a remote MySQL database server. This part of the project will solidify the learning of deploying Web and DB tiers of Web solution.

### Three-tier Architecture.

- The **Three-tier Architecture** is a client-server software architecture pattern that comprise of 3 separate layers.

![The three tier architecture](image/images/three-tier-architecture.png)


1. **Presentation Layer** (PL): This is the user interface such as the client server or browser on a laptop.

2. **Business Layer** (BL): This is the backend program that implements business logic. Application or Webserver.

3. **Data Access or Management Layer** (DAL): This is the layer for computer data storage and data access. **Database Server** or File System Server such as ***FTP Server*** or ***NFS Server*** 

### The 3-Tier Setup.

1. A Laptop or PC to serve as a client.

2. An EC2 Linux Server as a web server (This is where I will install WordPress)

3. An EC2 Linux Server as a database (DB) server.

The project will be carried out using *`RedHat`* **OS for this project**


# Implementing LVM on Linux Servers (Web and Database Servers)

Step 1. - Prepare a Web Server.

![Screenshot showing the server, the web-server and database server](image/images/web-server&database-server.png)

1. Launch an EC2 instance that will serve as "Web Server". Create 3 volume in the same AZ as a web server EC2, each of 10 GiB.
The video on this link show how to Add EBS Volume to an EC2 Instance [click here to watch the video](https://www.youtube.com/watch?v=HPXnXkBzIHw)

![Screenshot showing the add of EBS Volume to an EC2 instance](image/images/volume-db.png)


2. Attach all three volumes one by one to the Web Server EC2 Instance.

![Screenshot showing the attached volume](image/images/attached-volume.png)

3. Open up the Linux terminal to begin configuration.

4. I will have to use `lsblk` command to inspect what block devices are attached to the server. Notice names of the newly created devices. All devices in the Linux in /dev/ directory. Inspect it with `ls/dev/` and I have to make sure all 3 newly created block devices there- their names will likely be `xvdf`, `xvdg`, `xvdh`.

![Screenshot showing the 3 newly created block devices](image/images/lsblk-attached-volume.png)

4. Use `df -h` command to see all mounts and free space on your server

![Screenshot showing the mounts partition server](image/images/df-h-mounted-point.png)

5. Use `gdisk` utility to create a single partition on each of the 3 disks

![Screenshot showing the gdisk to create a partition](image/images/sudo-gdisk-dev-xvdf1.png)


![Screenshot showing the gdisk to create a partition](image/images/sudo-gdisk-dev-xvdf2.png)


![Screenshot showing the gdisk to create a partition](image/images/sudo-gdisk-dev-xvdfg1.png)


![Screenshot showing the gdisk to create a partition](image/images/sudo-gdisk-dev-xvdfg2.png)


![Screenshot showing the gdisk to create a partition](image/images/sudo-gdisk-dev-xvdfh1.png)


![Screenshot showing the gdisk to create a partition](image/images/sudo-gdisk-dev-xvdfh2.png)

After the partition.

5. Use `lsblk` utility to view the newly configured partition on each of the 3 disks.



![Screenshot showing the configured partition](image/images/lsblk-mounted.png)


6. Install  `lvm2` packaging using `sudo yum install lvm2`. Run `sudo lvmdiskscan` command to check for available partitions.


![Screenshot showing the lvm2 packaging](image/images/sudo-yum-install-lvm1.png)



![Screenshot showing the lvm2 packaging](image/images/sudo-yum-install-lvm2.png)


![Screenshot showing the lvm2 packaging](image/images/sudo-yum-install-lvm3.png)


Run `sudo lvmdiskscan` command to check for available.

![Screenshot showing the lvmdiskscan](image/images/sudo-lvmdiskscan.png)


7. Use  `pvcreate` utility to mark each each of 3 disks as physical volumes (PVs) to be used by LVM

`sudo pvcreate /dev/xvdf1`

`sudo pvcreate /dev/xvdg1`

`sudo pvcreate /dev/xvdh1`


![Screenshot showing the use pvcreate](image/images/pvcreate.png)


8. Verify that the physical volume has been created successfully by running `sudo pvs`

![Screenshot showing the created LVM physical volume](image/images/sudo-pvs.png)

9. Use `vgcreate` utility to add all 3 PVs to a volume group (VG). Name the VG **webdata-vg** 

`sudo vgcreate webdata-vg /dev/xvdf1 /dev/xvdg1 /dev/xvdh1`

10. Verify that the VG has been created successfully by running `sudo vgs`


![Screenshot showing the VG created running successfull](image/images/sudo-vgs.png)


11. Use `lvcreate` utility to create 2 logical volumes. apps-lv (**Use half of the PV size**), and **logs-lv Use the remaining space of the PV size**. **NOTE**: *apps-lv* will be used to store data for the Website while, *logs-lv* will be used to store data for *logs*.

`sudo lvcreate -n apps-lv -L 14g webdata-vg`

`sudo lvcreate -n logs-lv -L 14g webdata-vg`

12. Verify that the Logical volume has been created successfully by running `sudo lvs`

![Screenshot showing the logical volume created](image/images/sudo-lvs.png)

13. Verify the entire setup.

`sudo vgdisplay -v #view complete setup - VG, pv, and LV`

![Screenshot showing the vgdisplay](image/images/sudo-lvs-vgs-pvs.png)


14. Use `mkfs.ext4` to format the logical volumes with `ext4` filesystem

`sudo mkfs -t ext4 /dev/webdata-vg/apps-lv`

`sudo mkfs -t ext4 /dev/webdata-vg/logs-lv`

![Screenshot showing the formatting of logical volume](image/images/sudo-mkfs-ext4-apps-l.png)



![Screenshot showing the formatting of logical volume](image/images/sudo-mkfs-ext4-logs-l.png)


15. Create **/var/www/html** directory to store website files

`sudo mkdir -p /var/www/html`


![Screenshot showing the creation HTML directory](image/images/sudo-mkdir-p-html.png)

16. Create **/home/recovery/logs** to store backup of log data.

`sudo mkdir -p /home/recovery/logs`

![Screenshot showing the recovery logs](image/images/sudo-mkdir-recovery-logs.png)


17. Mount **/var/www/html** on **apps-lv** volume

`sudo mount /dev/webdata-vg/apps-lv /var/www/html/`

![Screenshot showing the mounted webdata vg](image/images/sudo-mounted.png)


18. Use **rsync** utility to backup all the files in the log directory **/var/log** into **/home/recovery/logs** (This is required before mounting the file system).


`sudo rsync -av /var/log/. /home/recovery/logs/`

![Screenshot showing the recovery logs](image/images/sudo-rsync1.png)


![Screenshot showing the recovery logs](image/images/sudo-rsync2.png)


19. Mount **/var/log** on **logs-lv** logical volume. (Note that all the existing data on /var/log will be deleted. That is why 15 above is very important).

`sudo mount /dev/webdata-vg/logs-lv /var/log`


![Screenshot showing the mounted logs](image/images/sudo-mount-vg-webdata-logs.png)


20. Restore log files back into **/var/log** directory.

`sudo rsync -av /home/recovery/logs/log/. /var/log`


21. Update `/etc/fstab` file so that the mount configuration will persist after restart of the server.

The UUID of the device will be used to update the `/etc/fstab` file;

`sudo blkid`


![Screenshot showing the sudo vi ect fstab for mount configuration](image/images/sudo-blkid.png)


sudo vi `/etc/fstab`

Update `/etc/fstab` in this format using UUID and leading and ending quotes should be removed.

![Screenshot showing the update etc/fstab](image/images/sudo-vi-etc-fstab.png)


22. Test the configuration and reload the daemon.

`sudo mount -a`

`sudo systemctldaemon-reload`

![Screenshot showing the sudo mount -a](image/images/sudo-mount-a.png)


![Screenshot showing the reload of the uuid configuration](image/images/sudo-systemctl-daemon-reload.png)


23. Verify the setup by running `df -h`, output must look like this:


![Screenshot showing the running setup by using df -h](image/images/sudo-systemctl-daemon-reload-df-h.png)



# Installing WordPress and Configuring to use MySQL Database

# Step 2 - Prepare the Database Server.

Launch a second RedHat EC2 instance that will have a role - 'DB Server' Repeat the same steps as for the Web Server, but instead of `apps-lv` create `db-lv` and mount it to `/db` directory instead of `/var/www/html/`


### Step3 - Install WordPress on  the Web Server EC2

1. Update the repository.
  
  `sudo yum -y update`

![Screenshot showing the sudo yum -y update](image/images/sudo-yum-y-update2.png)



![Screenshot showing the sudo yum -y update](image/images/sudo-yum-y-update3.png)



2. Install wget, Apache and it's dependencies.

`sudo yum -y install wget httpd php php-mysqlnd php-fpm php-json`

3. Start Apache.

`sudo systemctl enable httpd`

`sudo systemctl start httpd`

![Screenshot showing the sudo systemctl enable, start and status of httpd](image/images/sudo-systemctl-start&status-httpd.png)

4. To install PHP and it's dependencies.

`sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm`

`sudo yum install yum-utils http://rpms.remirepo.net/enterprise/remi-release-8.rpm`

`sudo yum module list php`

`sudo yum module reset php`

`sudo yum module enable php:remi-7.4`

`sudo yum install php php-opcache php-gd php-curl php-mysqlnd`

`sudo systemctl start php-fpm`

`sudo systemctl enable php-fpm`

`setsebool -P httpd_execmem 1`


![Screenshot showing the fedoraproject](image/images/sudo-yum-install-fedoraproject1.png)


![Screenshot showing the fedoraproject](image/images/sudo-yum-install-fedoraproject2.png)


![Screenshot showing the install yum-utilis-remirepo](image/images/sudo-yum-install-remirepo1.png)


![Screenshot showing the install yum-utilis-remirepo](image/images/sudo-yum-install-remirepo2.png)



![Screenshot showing the yum module reset PHP](image/images/sudo-yum-module-reset-php1.png)



![Screenshot showing the yum module reset PHP](image/images/sudo-yum-module-reset-php2.png)



![Screenshot showing the systemctl start & enable PHP](image/images/sudo-systemctl-start&enable-php-fpm.png)


5. Restart Apache.

`sudo systemctl restart httpd`

6. Download Wordpress and copy wordpress to `var/www/html`


`mkdir wordpress`

`cd   wordpress`

`sudo wget http://wordpress.org/latest.tar.gz`

`sudo tar xzvf latest.tar.gz`

`sudo rm -rf latest.tar.gz`

`cp wordpress/wp-config-sample.php wordpress/wp-config.php`

`cp -R wordpress /var/www/html/`


![Screenshot showing the creation of mkdir & cd wordpress](image/images/mkdir-wordpress&cd-wordpress.png)



![Screenshot showing the yum module reset PHP](image/images/sudo-yum-module-reset-php2.png)



![Screenshot showing the wordpress installation](image/images/sudo-wget-wordpress.png)



![Screenshot showing the cp wordpress to HTML](image/images/sudo-cp-r-wordpress-config.png)


7. Configure SELinux Policies.

`sudo chown -R apache:apache /var/www/html/wordpress`
`sudo chcon -t httpd_sys_rw_content_t /var/www/html/wordpress -R`
`sudo setsebool -P httpd_can_network_connect=1`

![Screenshot showing the sudo chown -R apache](image/images/sudo-chown-r-apache-apache-var-www-html.png)


# Step 4 - Install MySQL on your DB Server EC2

`sudo yum update`
`sudo yum install mysql-server`

![Screenshot showing the installation of MySQL-server](image/images/sudo-yum-install-mysql-server1.png)


![Screenshot showing the installation of MySQL-server](image/images/sudo-yum-install-mysql-server2.png)


Verify that the service is up and running by using `sudo systemctl status mysqld`, if it is not running, restart the service and enable it so it will be running even after reboot:

`sudo systemctl restart mysqld`

`sudo systemctl enable mysqld`

![Screenshot showing the systemctl restart & enable mysqld](image/images/sudo-systemctl-restart&enable-mysqld-db.png)


# Step 5 - Configure DB to work with WordPress

`sudo mysql`

`CREATE DATABASE wordpress;`

`CREATE USER `myuser`@`<Web-Server-Private-IP-Address>` IDENTIFIED BY 'mypass';`

`GRANT ALL ON wordpress.* TO 'myuser'@'<Web-Server-Private-IP-Address>';`

`FLUSH PRIVILEGES;`

`SHOW DATABASES;`

`exit`

# Step 6 - Cofigure WordPress to connect to remote database.
**Hint:** I have to open MySQL port 3306 on DB Server EC2. For extra security, I , have allow access to the DB Server **ONLY** from the Web Server's IP address, so in the Inbound Rule configuration specify source as /32


![Screenshot showing the configure WordPress](image/images/inbound-rule.png)

1. Install `MySQL` client and test that I have to connect from the Web Server to the DB server by using `mysql-client`

`sudo yum install mysql`

sudo mysql -u admin -p -h <DB-Server-Private-IP-address>

![Screenshot showing the database](image/images/show-database.png)


2. Verify if the it's successfully execute `SHOW DATABASES;` command and see a list of existing databases.

3. Change permissions and configuration so Apache could use WordPress:

4. Allow inbound TCP port 80 from the intended client CIDR. Restrict SSH to a trusted administrator address and keep database ports private; avoid opening administration or database access to `0.0.0.0/0`.

5. Try to access the web-browser from the link to the wordpress `http://<Web-Server-Public-IP-Address>/wordpress/`



![Screenshot showing the hosted wordpress](image/images/wp-admin-wordpress.png)


![Screenshot showing the hosted wordpress](image/images/wp-admin-wordpress1.png)


![Screenshot showing the hosted wordpress](image/images/wp-admin-wordpress2.png)

![Screenshot showing the hosted wordpress](image/images/wp-admin-wordpress3.png)


![Screenshot showing the hosted wordpress](image/images/wp-admin-wordpress4.png)


![Screenshot showing the hosted wordpress](image/images/wp-admin-wordpress5.png)


![Screenshot showing the hosted wordpress](image/images/wp-admin-wordpress6.png)


![Screenshot showing the hosted wordpress](image/images/wp-admin-wordpress7.png)