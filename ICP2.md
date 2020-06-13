# **BIG DATA PROGRAMING**

# **ICP 2**

## **To perform WordCount using Hadoop Map Reduce**

### Introduction:

1.To count the number of words in the sample file.

2.To count the number of words in the sample file that starts with A.

3.To identify the prime number or composite number using Map-Reduce


### Softwares Required:

Virtual Box,Cloudera VM

### Implementation:

1.Create a project in Eclipse and import the required external Jars from usr/hadoop/lib and from usr/hadoop/client.

2.Then create the necessary class files and export the project as jar files to /home/cloudera/ "name of jar" file.

3.Then execute the jar file using the following command.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp2/Outputs/Execution%20of%20Jar%20File.PNG)

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp2/Outputs/execution%20of%20wordcount%20jar.PNG).

4.After executing the Jar Files the output of WordCount is as follows.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp2/Outputs/output%20of%20Wordcount.PNG)

5.Then display the wordcount in the command prompt from success file in the following way.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp2/Outputs/viewofWordCountOutput2.PNG)

**6.Word Output in HUE Browser.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp2/Outputs/WordCount_Output.PNG)

**6.Word Output with A in HUE Browser.**

**Implementation:**

1.Identify the tokens that starts with a in the mapper function and count the tokens with A.The same can be performed in reducer also but for efficiency the function is performed inside the mapper.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp2/Outputs/WordCountWithA_output.PNG)


**6.Identification of PrimeNumber**

**Implementation:**

1.The Input is loaded in to hdfs inside the wordcount/primeInput folder

2.Inside the Mapper function the each and every element is passed to the combiner.The combiner combines the inputs incase if it is repeated and the unique value of the key is passed to the reducer.

3.Inside the reducer for every number with help of simple math logic the number is identified whether the number is prime or not.

**Identification of duplicates inside the reducer**

With the help of identifying the number of values that is mapped fro the mapper for every key we will be able to eliminate the duplicates inside the reducer.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp2/Outputs/PrimeOutput.PNG)














