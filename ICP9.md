# **BIG DATA PROGRAMMING**

# **ICP 9**

## **To perform operations of Kmeans and Mergesort and DFS in scala and spark**

### Introduction

To perform kmeans clustering algorithm ,merge sort and DFS using spark and scala

### Softwares Required

Spark

Winutils

Intellij with scala plugin


### QUESTION1-KMEANS CLUSTERING ALGORITHM

It is an unsupervised learning algorithm where we group similar type of observations based on the distance between them and also by their centres we will grouping them into clusters.

1.Here the number of clusters are selected randomly that is the k value.Here the crimedata dataset is taken as input.

2.The number of inputs range is also randomly selected.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/1.png)

 
3.First remove all the headers.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/2.png)
 
4.Cluster the data into into two classes using kmeans.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/3.png)
 
5.Then classify the observations into clusters by calculating the mean square error.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/4.png)
 
6.And also the centroids of the each cluster are calculated.

The output is as follows.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/5.png)

 

### QUESTION 2 - MERGE SORT

1.Created a method called merge sort which takes a list as input and it splits the list to the center until the center element becomes 0.

2.The value of n becomes the length of list divided by 2.

3.After the split the input becomes two sets of lists the right list and the left list and the merge sort method will be called to both and finally the outputs of the two merge sort methods will be combined as a single list.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/6.png)
 

**Input:**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/7.png)
 
**Output:**
 
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/8.PNG)
 
 
### QUESTION 3 -DFS

The DFS algorithm helps us to identify whether there is any path between any two nodes. It starts at the child of one node until it reaches another node.

1.The input taken in this problem is 

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/9.png)
 
Which means 1 has a connection with 7 and 9 and 7 has it with 1 and 8 and 8 has it with 7 and 9 and 9 has it with 1 and 8

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/10.png)
 
 
2.The input is starts with 1 which is passed in to a DFS method there will be one more method called DFS0 inside DFS which is a recursive function.

3.The function goes to another node once if a node is already visited once it is visited it goes to the next node.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/12.PNG)

4.And finally the output will be list of the nodes taken in the reverse order.

**Output:**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp9/outputs/11.png)



### Video link:


https://youtu.be/7IM6T3LxpYc






