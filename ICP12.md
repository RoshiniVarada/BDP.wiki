# **BIG DATA PROGRAMMING**

# **ICP 12**

## **Graph Frames and GraphX**

### Introduction

To perform an analysis on Distributed Collection of Data

### Softwares Required

Spark

Winutils

Intellij with scala plugin


### Initial setup:
Create the project and update the below dependencies for graphframes in the build.sbt file.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/33.PNG).

### QUESTION 1

### 1. Import the dataset as a csv file and create data frames directly on import then create graph out of the data frame created.


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/1.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/2.PNG).

Here the stations.csv and trips.csv files  are imported and dataframes are created.The schema is printed as below.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/3.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/4.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/5.PNG).


### 2.Concatenation of columns:

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/6.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/7.PNG).


### 3.Remove duplicates AND 4.Renaming Columns

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/8.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/9.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/10.PNG).


To remove the duplicates we are using the distinct on the id column on the station dataset. The distinct function takes only the unique records from the dataframe based on the key id.

And also here the column 'name' of the station data is renamed to 'id' and the columns of 'start station' and 'end station' is renamed into 'src' and 'dest' from the trip table.

### 5.OUTPUT DATAFRAME:

The dataframes of stations and trips are displayed below.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/11.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/12.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/13.PNG).


### 6.Create vertices , 7.Show some vertices AND 8.Show some edges

Here the vertices are created from the station dataset and edges from the trips dataset as below.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/16.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/14.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/15.PNG).



###  9.Vertex in-Degree AND 10.Vertex out-Degree

Here we are getting the in and out degrees and we are ordering them by descending order and limiting it to 5 values.


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/17.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/18.PNG).


### 11.Apply the motif findings.


In this code we are finding the motif as we are writing the pattern for the subgraph we haven taken as the product of a goes to product and vice versa. We are displaying the possibilities here.


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/19.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/20.PNG).

### 12.Apply Stateful Queries.

This code is to find the motif by carrying state along the path.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/29.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/30.PNG).

### 13.Subgraphs with a condition.

This is the code to retrieve all the data which has trip duration greater than 600.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/31.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/32.PNG).


### Bonus Questions

### 1.Vertex degree

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/21.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/22.PNG).

### 2.common destinations in the dataset from location to location.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/23.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/24.PNG).

### 3.HIGH IN DEGREE AND FEW OUT DEGREE:

In this code we are creating the in and out degree views and selecting the indegree, outdegree and id and joining them with inclusion of ids. Then creating the view and selecting the id from the view as ordering indegree as ascending and outdegree as descending and displaying them.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/25.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/26.PNG).

### 4.Save graphs generated to a file.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/27.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp12/outputs/28.PNG).

### Video link:

https://youtu.be/1uuGU_zzBE8





