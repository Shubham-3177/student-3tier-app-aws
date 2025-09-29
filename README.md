# Project: 3-tier Student App 🚀

## Overview
This project demonstrates a 3-tier Student Management Application deployed on AWS. The architecture includes VPC, Subnets, EC2 instances, RDS database, and Nginx/Tomcat servers.

![Project Overview](images/project-overview.png)

## Prerequisites
- VPC  
- Subnets  
- Route Table  
- EC2 instances  
- RDS Database  
- Java  
- Tomcat Server  

### **Create VPC** 🌐
- Name: VPC-3-tier  
- CIDR: 192.168.0.0/16  

![VPC](images/vpc.png)

### **Create Subnets** 🏘️
1. **Subnet-1**  
   - Name: Public-Subnet-Nginx  
   - CIDR: 192.168.1.0/24  

2. **Subnet-2**  
   - Name: Private-Subnet-Tomcat  
   - CIDR: 192.168.2.0/24  

3. **Subnet-3**  
   - Name: Private-Subnet-Database  
   - CIDR: 192.168.3.0/24  

4. **Subnet-4**  
   - Name: Public-Subnet-LB  
   - CIDR: 192.168.4.0/24  

![Subnets](images/subnets.png)

### **Create Internet Gateway** 🔌
- Name: IGW-3-tier  
- Attach IGW to VPC

### **Create Nat Gateway** 🔄
- Name: NAT-3-tier  
- Create in public subnet

### **Create Route Table** 🗺️
1. **RT-Public-Subnet**  
   - Add public subnet  
   - Add IGW  

2. **RT-Private-Subnet**  
   - Add private subnets  
   - Add NAT-IGW  

## Architecture 🏗️
![Resource Map](images/resource-map.png)

### **EC2 Instances** 💻
- **Nginx-Server-Public** → Create in public subnet → Allow ports: 80, 22  
- **Tomcat-Server-Private** → Create in private subnet → Allow ports: 8080, 22  
- **Database-Server-Private** → Create in private subnet → Allow ports: 3306, 22  

![EC2 Instances](images/ec2-instances.png)

### **Create Database In RDS** 🛢️
- Go To RDS  
- Create Database  
- Standard create  
- Free tier  
- DB name – `database-1`  
- Username – `admin`  
- Password – `Passwd123$`  
- VPC – VPC-3-tier  
- Connect to Instance → choose database instance  
- Public access – no  
- A.Z. – no preference  
- Create database  
- Edit security group → Add 3306 port  

![RDS](images/rds.png)

### **Connect To Nginx-Server-Public** 🔗
- Connect to instance  
- Change hostname  
- Create file with name `3-tier-key.pem`  
  - `vim 3-tier-key.pem`  
- Copy private key and paste it here

![NGINX-SERVER](images/nginx.png)

### **Now SSH into Database Server** 🖥️
- `sudo -i`  
- `sudo apt install mariadb-client -y`  
- `systemctl start mariadb`  
- `systemctl enable mariadb` 

![Database Instance](images/database.png)

**Log in to database:**  
-i `mysql -h rds-endpoint -u admin -pPasswd123$`  
> Note: Replace `rds-endpoint` with actual endpoint value

![Database Instance](images/mariadb.png)

- `show databases;`  
- `create database studentapp;`  
- `use studentapp;`  

**Create table:**  
  CREATE TABLE if not exists students(
    student_id INT NOT NULL AUTO_INCREMENT,
    student_name VARCHAR(100) NOT NULL,
    student_addr VARCHAR(100) NOT NULL,
    student_age VARCHAR(3) NOT NULL,
    student_qual VARCHAR(20) NOT NULL,
    student_percent VARCHAR(10) NOT NULL,
    student_year_passed VARCHAR(10) NOT NULL,
    PRIMARY KEY (student);
);

- show tables;

- Logout from database: exit


### **Back to nginx-server** 🔙

### **Now SSH into Tomcat Server** ⚙️
- `ssh -i 3-tier-key.pem ec2-user@ip-of-tomcat-vm`
- `sudo -i`
- `sudo apt install java -y`
- `curl -O https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.107/bin/apache-tomcat-9.0.107.tar.gz`
- `tar -xzvf apache-tomcat-9.0.107.tar.gz -C /opt/`
- `sudo tar -xzvf apache-tomcat-9.0.107.tar.gz -C /opt/tomcat --strip-components=1`

![TOMCAT SERVER](images/tomcat.png)

**Go to webapps directory and download `.war` file:**
- `cd /opt/apache-tomcat-9.0.107.tar.gz/webapps`
- `curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/student.war`

**Download MySQL connector:**
- `cd ../lib`
- `curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/mysql-connector.jar`

### **MODIFY context.xml** 📝
- `cd apache-tomcat-9.0.107/conf`
- Add below line [connection string]:
  <Resource name="jdbc/TestDB" auth="Container" type="javax.sql.DataSource"
          maxTotal="100" maxIdle="30" maxWaitMillis="10000"
          username="USERNAME" password="PASSWORD" driverClassName="com.mysql.jdbc.Driver"
          url="jdbc:mysql://DB-ENDPOINT:3306/DATABASE-NAME"/>

![Context.xml](images/context.png)

- cd ../bin

- chmod +x catalina.sh

- ./catalina.sh start

- exit

### **Back to nginx-server** 🔙

- sudo -i

- sudo apt install nginx -y

-  vim /etc/nginx/nginx.conf

- :set nu 

  location / {
    proxy_pass http://private-IP-tomcat:8080/student/;
    }

![Location Block](images/location.png)

- :wq ->save file

- systemctl start nginx


### **Go To Browser Hit Public-IP Nginx** 🌐

![Student Registration Form Output](images/registration-form-output.png)

![View Students Output](images/viewStudents-output.png)

