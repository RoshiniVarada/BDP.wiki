# **BIG DATA PROGRAMING**

# **ICP 3**

## **To perform Complex Algorithms using Map reduce**

### Introduction:

1.To perform Matrix multiplication using Map reduce

### Softwares Required:

Virtual Box,Cloudera VM

### Implementation:

1.Create a project in Eclipse and import the required external Jars from usr/hadoop/lib and from usr/hadoop/client.

2.Then create the necessary class files and export the project as jar files to /home/cloudera/ "name of jar" file.

3.Then execute the jar file using the following command.

Hadoop jar jarname classname inputpath outputpath

4.For Matrix multiplication create matrices M and N in the input as follows.

**Matrix M:**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Ouputs/Imput-M.PNG)

**Matrix N:**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Ouputs/N.PNG)

5.Then the output is displayed in eclipse/Intellij as follows

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Ouputs/output-Matrixmultiplication.PNG)

**6.Input in HUE Browser Matrix M**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Ouputs/M-matrix-cloudera.PNG)

**7.Input in HUE Browser Matrix N**
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Ouputs/N-matrix-cloudera.PNG)

**7.Output in HUE Browser**
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp3/Ouputs/output-cloudera.PNG)

**Implementation:**


1.The order of the matrices are set in the main method as mxn  and nxp inside the main method to the configuration.

2.Inside the mapper function the rows of the first matrix and the columns of the second matrix will be retrived , and the values are passed in a string separated by commas.

3.Once after the string starts with M it is an indication that it is from the Matrix M or Matrix N and from there the values of the name of the matrix,row,column,value (M,i,j,Mij) for Matrix M and (N,J,K,Njk) fro Matrix N are calculated in a row.

4.After getting the values mentioned in the mapper the reducer takes the values and with the help of the starting value(M or N) it will create two hash maps for both the matrices.

5.Then it performs the multiplication operation(Multiplication of row of the first matrix with the column of the second) and stores the values resulting to the positions in the respective i,k values(If a matrix is of the order mxn and another of nxp then the resultant will be of the order mxp).

6.Then the output is written into the file.

