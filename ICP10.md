# **BIG DATA PROGRAMMING**

# **ICP 10**

## **Data Frame and SQL in Spark**

### Introduction

Data Frame and SQL in Spark

### Softwares Required

Spark

Pyspark

Pycharm

### QUESTION 1  

**1.Import the dataset and create data frames directly on import.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/1.PNG)

**Output:**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/21.PNG)

**2.Save data to file.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/2.PNG)

**Output:**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/22.PNG)

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/23.PNG)

**3.Check for Duplicate records in the dataset.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/3.PNG)

**verification of duplicates if present or not after dropping.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/4.PNG)

**4.Apply Union operation on the dataset and order the output by CountryName alphabetically.**

Creating two tables male table and female table based on gender and merging them using union operation

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/5.PNG)

Ordering the output order by country.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/6.PNG)

**5.Use Groupby Query based on treatment.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/7.PNG)

### QUESTION 2

1.Apply the basic queries related to Joins and aggregate functions (at least 2)

**Join Query:**

Selecting the people both from the male and female tables joined by country

"select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Table_Male m join Table_Female f on m.Country = f.Country"

**output**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/8.PNG)

**Aggregate Function**

Calculating the sum of ages of all the people in the dataframe

"select sum(Age),count(Gender) from Survey"

**output**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/9.PNG)

**Join Query:**

Selecting the people both from the male and female tables joined by state

"select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Table_Male m left join Table_Female f on m.State = f.State"

**output**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/10.PNG)

**2.Write a query to fetch 13th Row in the dataset.** 

Identifying the 13 rows of the dataframe using limit to 13 then displaying the first row data in reverse order.

**Actual 13 th row in the csv file.**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/24.PNG)

**output**

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/11.PNG)


### BONUS QUESTION 1  

**1.Creating a dataframe from csv file usinhg custom generated schema.**

Creation of schema and generation of dataframe using schema.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/12.PNG)

output in the dataframe after generation

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/13.PNG)

The columns in the dataframe generated with schema.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/14.PNG)



### BONUS QUESTION 2

**Covariance or correlation can be performed on any two columns on dataframe that has integer ,float or double type but not string or object type. The dataframe that we have used consists of only one integer type column ie; age.Hence applying String indexing to the columns of other data to convert them to the int or double type.**

  
![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/16.PNG)

Creating a tableview for the above dataframe.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/17.PNG)

All the columns in the dataframe after encoding(This dataframe includes the original columns as well as the encoded columns)

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/18.PNG)

After converting in to float applying covariance on age_index and treatment_index columns

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/19.PNG)

**Inference:**

The covariance factor is negative which indicates the inverse variation between the age and treatment index


### BONUS QUESTION 3

Correlation also happens with any two integer,float or double columns and not applicable to string or object columns.The correlation takes the inputs of 
column names and method name.The standard correlation method applicable is Pearson method.

**Correlation with Itself**

Correlation between any column with itself  is 1 because the dependency or the variation of the column with itself is constant

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/15.PNG)

**Positive Correlation** 

If two columns are varying with each other proportionately the correlation factor is positive.Age and remote work has positive correlation in this case.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/25.PNG)

**Negative Correlation** 

If two columns are varying with each other inversely the correlation factor is negative.Age and treatment has negative correlation in this case.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp10/Outputs/20.PNG)




YouTube Link:
https://youtu.be/Z8QnQr9HpJY





