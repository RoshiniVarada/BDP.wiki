# **BIG DATA PROGRAMMING**

# **ICP 7**

## **To perform the queries using CASSANDRA**

### Introduction

To install Cassandra and to perform query analysis using Cassandra.

## Softwares Required

Cassandra

Python2

### Steps for installation of cassandra

1.Installation apache-cassandra-3.11.6-bin.tar file and extract tar file and set the environment variables

2.Download Python27 and set it as default python script by setting the environment variables. Incase if python2 and Python3 are installed  in the machine make sure that inside the python27 folder the exe file should have the name as python

3.Now the set the environment variables of python (which is python2) to the path

4.Make sure that python 2.7 is your python version by giving python --version in the command prompt.

5.Go to “D:\d\softwares\apache-cassandra-3.11.6\bin” in admin prompt.

6.Now type "cassandra.bat -f" to start the server.

7.Again go to “D:\d\softwares\apache-cassandra-3.11.6\bin”, now open cmd prompt and type “cqlsh” and start typing the commands.

### Creation of Keyspace

1.Create the keyspace in Cassandra using the following command.

CREATE KEYSPACE icp7 WITH REPLICATION={'class':'SimpleStrategy','replication_factor':3};

Here SimpleStrategy is replication strategy and replication_factor is 3. We are using the simple strategy over network strategy because all the types that are used in the simple types.The replication factor is 3 which indicates the copies of data.

Replication factor plays a key role in fault tolerance. During write operation the Coordinator sends a write request to the nodes and the default node will be the node selected in the partition.Incase if there is breakdown in any of the nodes or the default node the data will be acknowledged by the any one of the other two replicas since the replication factor is 3.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/1.PNG).

2.Now check whether the keyspace is created or not by listing all the keyspaces using the following command.

Desc keyspaces;

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/2.PNG).

3.Create the table “employee” in the keyspace using the following command.

create table employee(employee_id int primary key,department text,lastname text,years_with_company int,hiredate date,jobtitle text,salary int,managerid int);

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/3.PNG).


4.Load the data into the employee table using the following command.

Copy employee(employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) from 'D:\Downloads\employee_entries.csv' with HEADER=true;

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/4.PNG).


### Question 1-Display the employee details

Display the employee details from the table using the following command.

select * from employee;

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/5.PNG).

### Question-2- list name and salary

Display the name and the salary of the people whose jobtitle is clerk using the following command.

Since the role clerk is not present in the table insert the record using the following command.

Insert into icp7.employee(employee_id, department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) values (9, 'Engineering', 'Paul',3,'2018-08-23','clerk',50000,3);

Now check the name and salary of the employee whose jobtitle is clerk using the following command.

select lastname,salary from employee where jobtitle='clerk' allow filtering;

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/6.PNG)


### Question 3- lastname,jobtitle,salary of  employee whose hiredate is 18th feb,2018

Display the data using the following command

select lastname,jobtitle,salary from employee where hiredate='2000-02-18'allow filtering;

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/7.PNG).


### Question 4- lastname,salary  of employee

Display the lastname,salary  details from the table using the following command.

select lastname,salary from employee;

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/8.PNG)


### Question 5- lastname,salary,managerid whose salary =45000

Display the lastname,salary,managerid whose salary =45000 details from the table using the following command.

select lastname,salary,managerid from employee where salary=45000 allow filtering;

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/9.PNG)


### BONUS QUESTION

**Steps to perform bonus question**

1. enable user defined functions=true;(for java)
enable_scripted_user_defined_functions:true;(for javascript)
in location\apache-cassandra-3.11.6\conf\cassandra.yaml file


*This option allows the user to write their own functions in cqlsh

2.After doing these changes use the “run cassandra.bat -f” command to run the server again.(In this case close the previous running server.)

3.Since lastname is not the primary key of the table and since the table is already created create a custom index inorder to access the table details with the lastname

4.The custom index can be generated using the following command.

Here the pattern given is with the people whose name starts with a pattern.So the mode is “prefix”.If the pattern is at the end it should be “contains”.
CREATE CUSTOM INDEX firstname_idx ON employee (lastname) USING 'org.apache.cassandra.index.sasi.SASIIndex' WITH OPTIONS = {'mode': 'PREFIX', 'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.StandardAnalyzer', 'case_sensitive': 'false'};

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/10.PNG)

5.Incase if the index is created by mistake use the following command.

Drop index IF EXISTS icp7.firstname_idx;


**BONUS QUESTION-1-Display the names of the people whose name starts with capital letter**


1.For this purpose create a custom function displayname using the javascript function using the following command.


CREATE FUNCTION IF NOT EXISTS displayname (column TEXT) 
RETURNS NULL ON NULL INPUT 
RETURNS text 
LANGUAGE javascript AS 
$$ column.charAt(0).toUpperCase() + column.slice(1) $$;


2.Display the data using the following command.

select displayname (lastname) from employee ;

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/11.PNG)


3. Display the data of the people whose name starts with “s” using the following command.

select displayname (lastname) from employee where lastname like 's%';


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/15.PNG)


**BONUS QUESTION-2-Display the length of the lastname**


1.For this purpose create a custom function len using the java function using the following command.

CREATE FUNCTION IF NOT EXISTS len (input text) CALLED ON NULL INPUT RETURNS int LANGUAGE java AS 'return input.length();';

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/12.PNG)


2. Display the length of name starts with “s” using the following command.

select len(lastname) from employee where lastname like 's%';


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp7/screenshots/13.PNG)































