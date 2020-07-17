# **BIG DATA PROGRAMMING**

# **ICP 11**

## **Apache spark streaming**

### Introduction

To learn about apache spark streaming

### Softwares Required

Spark

Pycharm

### QUESTION 1  

**Spark Streaming using Log File Generator **

1.Taken a text file called lorem.txt to generate log files.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/1.PNG)

2.Ran the file.py to generate the log files.For this create the log folder in the current path where the sourcecode is present.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/2.PNG)

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/3.PNG)

3.Simultaneously run the streaming.py file which takes the generated log files and split the each line with delmiter space and then map with each word with 1 and uses the reduce by key to count the words.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/4.PNG)

**Example:**

Say if the line is

hi this is roshini hi

Then the output at the mapper is 

(hi,1)
(this,1)
(is,1)
(roshini,1)
(hi,1)

Then the output at the reducer is 

(hi,2)
(this,1)
(is,1)
(roshini,1)

So the output after streaming is

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/5.PNG)

### QUESTION 2

**Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket. **

1.Install the netcat package from the link provided below and give nc as password while extracting.

https://joncraton.org/files/nc111nt.zip

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/6.PNG)

2.Put all the files extracted into a folder and set the path of the folder in the path of the environment variable.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/7.PNG)

3.Now open the command prompt and type nc -l -p 8090 ( the port number can be any port of our choice)

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/8.PNG)

Mention the same port number in the socketProgram.py. Inside the file please provide the path of the spark home.Install the findspark using pip install findspark or using auto import.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/9.PNG)

Here also the output is generated after mapping and reducing like explained in the previous question and the output is as follows.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/10.PNG)

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/11.PNG)

### Bonus question

For the bonus question also stream the data from tcp socket created in the port 6090

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/12.PNG)

Now open the command prompt and provide the input as follows.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/13.PNG)

Here the data that is given as the input in the command prompt is splitted into lines which willagain be split into words seperated by space.Now each word will be mapped with its length and the reducer groups each group of words with the same length and gives the output.

**Example:**
 
If  the input is

hi i am roshini

The output at the mapper is 

(2,hi)  //here is 2 the length of the word hi
(1,i)
(2,am)
(7,roshini)

The output at the reducer is

(2, hi,am) //here hi and am has the same length
(1,i)
(7,roshini)

Therefore the output is as follows.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/14.PNG)

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp11/outputs/15.PNG)

**Video link:**

https://youtu.be/5zkKL19BH4k
