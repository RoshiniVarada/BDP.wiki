# **BIG DATA PROGRAMMING**

# **ICP 14**

## **Apache SparkMLIB**

### Introduction

To Analyse the Machine Learning algorithms using PySpark ML Libraries

### Softwares Required

Pyspark

Python3

Jupiter Notebook


### Initial setup:

Install pyspark,findspark and initialize the findspark.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/1.PNG).

## Question1

### Question1: Classification: Naive Bayes.

1.Importing the dataset and creating the dataframe.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/2.PNG).

2.Changed the required columns into integer data type

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/3.PNG).

3.Get the accuracy using Naive Bayes algorithm

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/4.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/5.PNG).

Inference:
The smoothing value is increased here to normalize the data so that the features with zero or very higher probabilities may not effect the average probable features.From the above it can be observed that the increase in smoothing factor increases the accuracy

### Question1: Classification:Decision Tree 

Applied Decision tree algorithm on the created train and test data from the input data frame and got the accuracy.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/6.PNG).

### Question1: Classification:Random Forest

Applied Random forest algorithm with change in the value of input number Trees

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/7.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/8.PNG).

## Question2

### Question2: Clustering:Kmeans algorithm

Created spark data frame using the data set diabetes and applied Kmeans algorithm

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/9.PNG).

## Question3

### Question3: Regression:Linear Regression

Created dataframe using the given data set and applied Linear Regression algorithm.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/10.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/11.PNG).

### Question3: Regression:Logistic Regression

Applied logistic regression algorithm on the same dataframe which has been created for linear regression.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp14/outputs/12.PNG).

**YouTube Link**

https://youtu.be/CZ30Z8rElcI