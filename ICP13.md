# **BIG DATA PROGRAMMING**

# **ICP 13**

## **Graph Frames and GraphXAlgorithms**

### Introduction

To perform an analysis on Graph Frames and GraphXAlgorithms in Spark

### Softwares Required

Pyspark

Python3

Jupiter Notebook


### Initial setup:

Install pyspark,graphframes,findspark and install the graph frames jar file from the spark website.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/1.PNG).

### Question 1:Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

Importing the csv files.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/2.PNG).

Stations data frame

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/3.PNG).

Creating vertices from Stations data frame

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/4.PNG).

Creating edges from Trips data frame

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/5.PNG).

Creating graph frame using vertices and edges created.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/6.PNG).

### Question 2:Triangle Count

Triangle count on the created graphframe.Triangle count computes the number of triangles passing through each vertex.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/7.PNG).

### Question 3: Find Shortest Paths w.r.t. Landmarks

Computes the shortest paths to the given set of landmark vertices,where the names of the landmarks are specified by vertex id column.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/8.PNG).

### Question 4: Apply Page Rank algorithm on the dataset.

 Identifies important vertices on the graph based on connections

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/9.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/10.PNG).

### Question 5: Save graphs to a file.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/11.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/12.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/13.PNG).

### BONUS QUESTION:

### 1.Apply Label Propagation Algorithm

The label propagation algorithm  assigns labels to previously unlabeled nodes in a graph at the start of the algorithm and updates their state at every super step.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/14.PNG).

### 2.BFS Algorithm

Search from Japan Town to MLK library

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/15.PNG).


![](https://github.com/RoshiniVarada/BDP/blob/master/Icp13/outputs/14.PNG).