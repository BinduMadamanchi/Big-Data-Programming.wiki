## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 
## Lab Assignment 1

## Task 1: 

### Problem: To implement the Mapreduce algorithm on finding facebook friends.

* Given that facebook has a list of friends and given that friends can be bidirectional.They want to precompute the calculations in order to reduce the processing time by using the disk space they have.
So here iam asked to calculate the everyone's common friends once a day using map reduce by using the disk space.

When the following input is given to the map reduce algorithm :

A -> B C D
B -> A C D E
C -> A B D E
D -> A B C E
E-> B C D

Then, it should generate the following output:

(A B) -> (C D)
(A C) -> (B D)
(A D) -> (B C)
(B C) -> (A D E)
(B D) -> (A C E)
(B E) -> (C D)
(C D) -> (A B E)
(C E) -> (B D)
(D E) -> (B C

### Approach Followed:

The approach that i have followed is :
In map phase,the input data is splitted into blocks(i.e.,more number of inputs ) and will be formed in the format of key value pairs.
And in grouping phase, grouping of values with respective keys is done and this will be sent as input to reducer. 

And in reducer phase, it will group the data and intersection is performed.

### Configuration:

The pom.xml is modified in Intellij as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP3/Documentation/pom-xml.JPG?raw=true)

The pom.xml have all the configurations like the libraries and the jars required to run the program. Maven automatically helps us in downloading all the required files through the configuration defined in pom.xml.

* Input:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task%201/Task1-2.PNG?raw=true)

* Code Snippet with execution part:

We can see both the mapper and reducer classes along with main method:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task%201/Task1-1.PNG?raw=true)

* Output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task%201/Task1-3.PNG?raw=true)


### Evaluation & Conclusion:

The mapreduce algorithm in this case of finding a friends on facebook helps as mapper and reducer functions will be performed at same time on a many number of input blocks and the process is quick.

## Task 2:

### Problem: To calculate the occurances of each term in all of the documents given

### Approach:

When we pass the input to the mapper class,it will categorize the input in the form of key value pairs(i.e., categorizes the data into blocks based on the values of the same key) and then passes the same to reducer class or reducer phase. 

In reducer phase, the sum will be performed and it keeps count of the iterations. It will gives the number of times present in the document and then the sum will be added.

###Configurations:

I have used IntelliJ to perform this task.
Also i have modified the pom.xml as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP3/Documentation/pom-xml.JPG?raw=true)

* Input:

* Input 1(or Document1) :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task2/Task2-2.PNG?raw=true)

* Input 2(or Document2) :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task2/task2-3.PNG?raw=true)


* Output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task2/task2-4.PNG?raw=true)

* Code Snippet:

We can see the main class consisting of both the mapper and reducer classes:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task2/task2-1.PNG?raw=true)

### Evaluation & Conclusion:

Using the map reduce, we are improving the efficiency that is simaltaneously both the mapper and reducer can be applied on many number of input blocks.


## Task-III : By considering one of the dataset from the given datasets,

### a) Need to create a Hive table with Complex data types, using the built-in functions in queries and perform 10 intuitive queries in dataset.

I have considered the superheros dataset to perform this task.

Initially i have downloaded the superheros csv file from kaggle .Then imported this data this Hive as shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive_table.JPG?raw=true)

And then performed the following 10 queries on the data:

### Queries:

* Query1 :

To get the heros whose eye color is Blue.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive1.JPG?raw=true)

* Query 2 :

To get the top 10 heros published by 'Marvel Comics'
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive2.JPG?raw=true)

* Query 3 :

To display the maximum height of the heros group by gender.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive3.JPG?raw=true)

* Query 4:

To count the number of heros who are not fair but short.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive2.JPG?raw=true)

* Query 5:

To display top 5 names  heros by concatination of height and weight based on skin color 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive5.JPG?raw=true)

* Query 6:

To display the average height and weight of the heros whose gender is not female and Alignment is good
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive6.JPG?raw=true)

* Query 7 :

To list the top 10 heros who have good physique.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive7.JPG?raw=true)

* Query 8:

To display all the publishers whose name start with 'a'
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive8.JPG?raw=true)

* Query 9:

To list all the heros who have both the eye color and skin color as "blue"
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive9.JPG?raw=true)

* Query 10:

To display the heros who are less in weight but not females and name starts with 'A'.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Hive10.JPG?raw=true)


### 2)Solr: Need to create a solr collection and then add the required field types to schema.xml. And then perform 10 intuitive queries in dataset with atleast 5 of them the nested queries. Also need to record the time taken for execution of these queries.

 ### Approach Followed:

I have downloaded the zomato.csv file to perform these queries.

Then in Solr, i have created a collection named "zomato2" by following the queries given in the ppt.

* Configuring the schema.xml file in solr:

  So after creating the core and collection, schema.xml file need to be updated(added) with the new field types(i.e, the columns of the dataset).

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Schema.JPG?raw=true)

* After modifying the xml file, in documents section under the collection, we need to import the dataset. here is now it looks:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/Solr%20Success.JPG?raw=true)

* Query1:

A query to display the restaurants with best customer satisfaction.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr1.JPG?raw=true)

* Query 2:

A query to list all the cuisines in Hyderabad which have 'Excellent' rating
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr2.JPG?raw=true)

* Query 3:

To list the restaurants and cuisines in 'Banjara Hills' which will deliver food.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr3-1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr3-2.JPG)

* Query 5:

To get the list of the restaurants that come under Indian Cuisine.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr4.JPG?raw=true)

* Query 6 :

To get the list of restaurants where we can reserve the tables in Hitech City,Hyderabad
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr5.JPG?raw=true)

* Query 7 :

To get the top 15 costliest restaurants in "Singapore"
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr6.JPG?raw=true)

* Query 8:

To get all the restaurants with good ratings but are inexpansive.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr7.JPG?raw=true)

* Query 9:

To list the top 10 most famous restaurants:
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr8-1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr8-2.JPG?raw=true)

* Query  10:

 Get the restaurant with best rating color sorted in descending order of Votes
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab1/Documentation/Task3/solr11.JPG?raw=true)


### Video Link:[Video Link](https://drive.google.com/drive/folders/1CtyWTHfM4HYSkgAvZxixlNo3TbEzaIvD?usp=sharing)


































