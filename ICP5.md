# **BIG DATA PROGRAMMING**

# **ICP 5**

## **To perform the queries using Sqoop and Hive**

## Softwares Required:

1.Sqoop and mysql database connector should be installed.

## Creation of Database

1.Type the below command to start the sql service.

 "sudo service mysqld start" 

2.To go inside the cloudera mysql use  "mysql -uroot -pcloudera" command.

3.Then create the database using the following command.

 "create database icp5db";


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/installation-1.PNG).


### Problem 1 -Importing and exporting data between RDBMS and HDFS

1) a).Import the data from Sql to HDFS

    1.Create a table students and insert values into it in sql using the command below.

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-1-a-1.PNG).

   2.Now import the data from sql to HDFS using the below command.

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-1-a-2.PNG).

	* The command should be "sqoop import --connect jdbc:mysql://localhost/icp5db --username root --password cloudera --table students --m 1; " if we want to set the number of mappers to 1.

	* In case if we did not set the mapper value by default value of the mappers accessing RDBMS will be 4.

 3.The output can be visualised in hue browser as below.
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-1-a-3.PNG)

 Inside the file.
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-1-a-4.PNG)

1) b).Exporting the data from HDFS to SQL.

    1.Create a table "student_export" in SQL.

    2.Export the data from HDFS to SQL using the below command.

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-1-b-1.PNG).

    3.Check the outputs from the student_export table using the below command.

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-1-b-2.PNG).

### Problem 2 -Importing and exporting data between SQL and HIVE

1) a).Import the data from SQL to HIVE

    1.Create a table students2 and insert values into it in SQL using the command below.

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-a-1.PNG).

   2.Now import the data from SQL to HIVE using the below command.

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-a-2.PNG).

   3.The output can be visualised in hue browser as below.

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-a-3.PNG).  

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-a-4.PNG).

1) b).Exporting the data from HIVE to SQL.

    1.Create a table "moviesdb" in SQL.

    2.The movies data in hive is as follows.

     ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-1-1.PNG).

    3.Export the data from HIVE to SQL using the below command.

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-1.PNG).

    4.Check the outputs from the moviesdb table using the below command.

        "select * from moviesdb";

    ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-2.PNG).

### Exporting the data using complex data types.

    1.Consider the dataset which has the complex data types such as array for a single column.
   
 ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-3.PNG)

    2.Create the table Temperature in SQL using the folowing command.

   ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-4.PNG).

   3.Load the data from the temperature dataset in the downloads to the hive.

   ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-5.PNG).

   4.Now the table in the HIVE Can be viewed in the command prompt using the below command.
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-6.PNG)
   5.Data inside the file can be viewed in the command prompt using "cat" command.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-7.PNG).

   6.The data can be visualised in Hive.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-8.PNG).

    
**Exporting complex data like array can be done by using "varchar" type for the temperature or otherwise by taking each value and filling it to the column.(like mytemp[0],mytemp[1]).Here in this case "varchar" is used.**

  7.Now the data is exported into the SQL table using the below command.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-9.PNG).

  8.The data can be viewed in the SQL table using the following command.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-2-b-10.PNG).

### Problem 3-Analysis of hive Data.

1.To perform wordcount on movies data.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-3-1.PNG).

     The output can be visualised in Hive as below.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-3-1-1.PNG).

2.To perform the analysis and statistics on movies data.

   ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-3-2.PNG).

   **The analysis gives us the information about number of files,number of rows,raw data size,total data size,no of mappers and no of reducers that are involved in the process.**

3.To display the data with a particular pattern.

   ![](https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Outputs/question-3-3.PNG).

For all the commands please refer to the below text.

https://github.com/RoshiniVarada/BDP/blob/master/Icp5/Commands/commands-scoop


