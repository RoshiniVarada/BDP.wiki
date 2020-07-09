# **BIG DATA PROGRAMMING**

# **ICP 8**


## **To perform operations of wordcount and secondary sort in scala and spark**


### Introduction


To perform wordcount and secondary sort in scala


## Softwares Required


Spark

Winutils

Intellij with scala plugin


### Steps for installation of spark and scala


1.Install spark for suitable version of Hadoop.

2.Set the path of the spark home folder in the environmental variables.

3.Set the path of the bin folder in the path variable of the system environmental variables.

4.Now download the winutils and place it inside the bin of the spark.

5.Now type spark-shell and check the scala version.

6.Now install intellij and add scala plugin to the software.


### Creation of project in Intellij


1.Create a new project in intellij and select scala and sbt

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/1.png)
  
2.Now click next and give the project name

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/2.png)
 
3.Now create the scala project as below.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/3.png)
 
4.Now put the dependencies inside the build.sbt folder

libraryDependencies ++= Seq(

  "org.apache.spark" %% "spark-core" % "2.1.0",

  "org.apache.spark" %% "spark-sql" % "2.1.0"
)

5.Now create a new package inside the scala folder and create  a scala object called wordcount.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/4.png)

 
6.Now create a run configuration with main class as packagename.objectname and set the arguments as input output and select the default jdk.

### Question1 -WordCount

7.Now create an input folder inside the project and give the input as

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/5.png)

 
8.The spark wordcount takes place in three phases like the map,flat map,reduce

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/6.png)
 
The input which we are giving will be splitted into lines and later in to words with the help of flat map and each word is mapped with a 1 with the help of the map function which later undergoes reduction to key value pairs of wordcount.

9.The input of the Hadoop wordcount is as follows.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/7.png)

The flow of the program is as follows.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/28.PNG)
 
10.The input file is splitted into lines using the flat map

The output after flat map


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/8.png)

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/9.png)
 
 
11.The output after map phase

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/10.png)

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/11.png)
 
 
12.The output after reduce phase.
 
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/12.png) 

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/13.png) 


 
**Two Spark Transformations and Actions**

1.The spark transformations involved here are map and flatmap.

2.And the actions are count() , map() and take()

3.The count() function is used to calculate the number of words in the input .Here the input contains all the values in the words with the filter as “Roshini”.
 
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/14.png)
 
4.The top() function is used to display the top words after flat map in the file.Here top 8 values are displayed.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/15.png) 
 
5.The take() function helps to take the first fixed number of values in the input.

The input here is 

**Hello I am Roshini**

**Hello This is Roshini**

**This is BDP class** 

  where

**Hello I am Roshini**

**Hello This is Roshini**

 is the output.
 
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/16.png) 


### Question 2 - Secondary Sort:


1.The input file for the secondary sort is

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/20.PNG) 

2.Now map the inputs of k1-k2,k4.


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/21.PNG) 


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/22.png) 
 
 
3.Grouping the data with the key-value pairs and mapping the data correspondingly.


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/23.png) 

 
4.The output after mapping the key-value pairs.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/24.png) 


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/25.png) 
 
 
5.Now setting the partitions or the number of reducers to 1 to match the output given.(The default reducers or partitions is 2)



![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/26.png) 

 
6.The output after partition is as follows.

 
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp8/outputs/27.png) 



The video link:

https://youtu.be/mag29tfIzHw








