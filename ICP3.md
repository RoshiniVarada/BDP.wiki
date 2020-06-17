# **BIG DATA PROGRAMMING**

# **ICP 3**

## **To perform Complex Algorithms using Map reduce**

### Introduction:

1.To perform Matrix multiplication using Map reduce

2.To identify the shortest distance between the nodes in the system (BFS) Using map reduce

### Softwares Required:

Virtual Box,Cloudera VM

### Implementation:

1.Create a project in Eclipse and import the required external Jars from usr/hadoop/lib and from usr/hadoop/client.

2.Then create the necessary class files and export the project as jar files to /home/cloudera/ "name of jar" file.

3.Then execute the jar file using the following command.

Hadoop jar jarname classname inputpath outputpath

4.For Matrix multiplication create matrices M and N in the input as follows.

**Matrix M:**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Outputs/Imput-M.PNG)

**Matrix N:**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Outputs/N.PNG)

5.Then the output is displayed in eclipse/Intellij as follows

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Outputs/output-Matrixmultiplication.PNG)

**6.Input in HUE Browser Matrix M**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Outputs/M-matrix-cloudera.PNG)

**7.Input in HUE Browser Matrix N**
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Outputs/N-matrix-cloudera.PNG)

**7.Output in HUE Browser**
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Outputs/output-cloudera.PNG)

**Implementation:**


1.The order of the matrices are set in the main method as mxn  and nxp inside the main method to the configuration.

2.Inside the mapper function the rows of the first matrix and the columns of the second matrix will be retrived , and the values are passed in a string separated by commas.

3.Once after the string starts with M it is an indication that it is from the Matrix M or Matrix N and from there the values of the name of the matrix,row,column,value (M,i,j,Mij) for Matrix M and (N,J,K,Njk) fro Matrix N are calculated in a row.

4.After getting the values mentioned in the mapper the reducer takes the values and with the help of the starting value(M or N) it will create two hash maps for both the matrices.

5.Then it performs the multiplication operation(Multiplication of row of the first matrix with the column of the second) and stores the values resulting to the positions in the respective i,k values(If a matrix is of the order mxn and another of nxp then the resultant will be of the order mxp).

6.Then the output is written into the file.

# Bonus Question:

## **Implementing BFS and to identify the shortest distance between each and every node**

**Implementation:**

1.Initially the input and the output paths are set.

2.The input node system that is considered in the problem is shown as below.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Outputs/Bonus%20question%20input%20diagram.PNG)

3.The same input can be defined in the input file with the below format.

**sourcenode <space> distance<space> destination :**

4.So the input in this use case can be given as follows.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Outputs/bfs%20input.PNG)

5.Inside the mapper function the inputs in the file separated by space or tab is converted to string and each character is passed into a string array.

6.After that it is splitted with the column in order to make sure visting to a node is completed and the mapping will be done  in the pairs of values and nodes.

7.The mapper output for the example will be 

1 NODE 2:

1 VALUE 1:

1 VALUE 3:

3 NODE 2:

3 VALUE 3

3 VALUE 5:

and so on...

8.Once after the mapping is done,It goes to the reducer and it identifies the key value node and identifies the least distance value for every node once after the node gets completed the distances mapping of that one will be the next path of the next input file.

9.Similarly the least distances of the all the nodes in the system will be mapped and plotted in the output file as follows.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Outputs/bonus%20output.PNG)


