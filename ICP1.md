# **BIG DATA PROGRAMMING**

# **ICP 1**

## **Visualization of Hadoop file with Hue**

### Introduction:

To combine two data files and visualize the file in Hue 

### Softwares Required:

Virtual Box,Cloudera VM

### Implementation:

**1.Create a directory in the hdfs using the following command**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/making%20input%20directory.PNG)


**2.Copy the shakespeare text file from desktop to the input folder**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/copying%20shakespeare.PNG)


**3.Copy the wordlist text file from desktop to the input folder**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/copying%20wordlist.PNG)


**4.Now append the wordlist file to the shakespeare file.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/append%20wordlist%20to%20shakespeare.PNG)


**5.Now view the head of the appended file in the hue browser inside the input folder**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/hue%20browser%20start.PNG)


**6.Now view the end of the appended file in the hue browser inside the input folder**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/hue%20browser%20end.PNG)


**7.The head of the appended file can be visualised in the command window using the following command.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/head%20command.PNG)


**8.The tail of the appended file can be visualised in the command window using the following command.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/tail%20command.PNG)



**9.Now the data appended is considered as the third dataset and all the three inputs are placed in the input folder as follows inside the hdfs input folder.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/hdfs_input_folder.PNG)


**10.Now the files in the input folder are merged using get merge command**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/getmerge_and_output.PNG)


**11.Now the three data sets inside the input folder can be visualised in the hue browser inside the output folder.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp1/hdfs_final_merge.PNG)















