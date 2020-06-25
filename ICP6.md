# **BIG DATA PROGRAMMING**

# **ICP 6**

## **To perform the queries using SOLR**

### Creation of Instance

1.Create the musicdata schema configuration

 " solrctl instancedir --generate /tmp/musicdata" 


2.Edit the schema.xml inside the configuration folder to change the attributes based on the dataset given. The data types remain as usual for like the normal query based system. In this case the overall attribute is taken as a float attribute.Just keep the flag required as true only for the unique key.(reviewerID) in this case.

   “gedit /tmp/musicdata/conf/schema.xml”

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/3.PNG).

Set the unique Id at the bottom of the file to the required attribute that is set at the beginning of the schema creation.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/4.PNG).


3.creation of instance directory

     “solrctl instancedir --create musicdata /tmp/musicdata”


4.creating collection

      “solrctl collection --create musicdata”

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/1.PNG).

5.After creating the collection open the solr browser in the cloudera web browser and selection the created collection on the leftside dropdown and go into the documents in the collection.

6.In the documents section select the document type to csv.Then copy paste all the data inside the music dataset csv file to the documents field and submit the document.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/2.PNG).


## Question-1 Music Data Set

### Keyword Matching

It returns the data only if the query parameter exactly matches with the field data.

1.Searching a keyword “Michael” in the data set.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/5.PNG).

2.Searching a phrase in the dataset.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/6.PNG).

3.Searching at a time for two different values using “and” operation.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/7.PNG).

4.Performing AND & OR operation.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/8.PNG).


### Wildcard Matching

It returns all the data from the field mentioned in the query, if it contains the query parameter.

5.Searching all instances of the keyword Michael in the name attribute.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/9.PNG).

6.Returns all the instances where the reviewText string starts with “Not” and ends with “vibration”.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/10.PNG).

**Inference**

Here it can be observed that keyword matching is the subset of the wildcard matching.


### Proximity Matching

It identifies if the attribute mentioned in the query has the keywords with the proximity factor provided.

7.Returns all records whose summary has good in the range of 4.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/11.PNG).


### Boost

8.It gives importance to the attributes which has a boosting factor. The boosting factor taken in this case is 1.5 but in fact this is a variable factor it can be 2,3,5 etc.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/12.PNG).


### Range Queries

It gives the results whose attribute value falls in the range mentioned.

9.Finds all the data whose overall rating is between 3 to 4 includes 3 and 4.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/13.PNG).

10.Finds all the data whose overall rating is greater than or equal to 4

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/14.PNG).

11.Finds all the data whose overall rating is less than or equal to 4

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/15.PNG).

12.Finds all the data whose overall rating is not equal to 5

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/16.PNG).

13.Returns all the data that contains the overall field.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/17.PNG).


### Fuzzy logic

It gives the results if the attribute has an approximate value that is mentioned in the query parameters.


14.It gives all the results with the reviewer name like “Keood”.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q1/18.PNG).


## Question-2 Book Data Set

## Creation of Instance,Schema and Collection

1. solrctl instancedir --generate /tmp/stock

2. gedit /tmp/stock/conf/schema.xml

3. solrctl instancedir --create stock /tmp/stock

4. solrctl collection --create stock

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/1.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/2.PNG).

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/3.PNG).

*   Here the book price is taken as type float and bookinStock is taken as Boolean

### Sort

It sorts based on the attribute mentioned in the sort in the order (asc or desc) as mentioned in the sort parameter.

5.Gives the results of all the records with category book and bookprice in the descending order
  q=> “catbook”:”book” ; sort=> bookprice desc

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/4.PNG).

### Filter
It helps in combining the queries.

6.Returns the data with name like “thron” and bookprice equals to 7.99.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/5.PNG).

### Fuzzy Logic

7.Returns the data that matches the name like “thron”

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/6.PNG).

8.Identifies if there are any books in stock

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/7.PNG).

9.Books with author name george.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/8.PNG).

10.Name of the books that exactly matches “A Game of Thrones”

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/9.PNG).

### Proximity match

11.Books which A and Thrones within the proximity of 3

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/10.PNG).

### Boost

12.Books which genre “scifi” or “fantasy” with a boosting factor and the books with overall 7 or 8.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/11.PNG).

13.Books with price 5.99 and genre fantasy.

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/12.PNG).

### Range

12.Books with price 3 to 8

![](https://github.com/RoshiniVarada/BDP/blob/master/Icp6/outputs/q2/13.PNG).


The schemas and the commands can be found in the below link


https://github.com/RoshiniVarada/BDP/tree/master/Icp6/Commands%20and%20schema










































