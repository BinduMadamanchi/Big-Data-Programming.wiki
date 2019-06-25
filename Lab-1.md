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


### Evaluation:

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












 


## Task-III : By considering one of the dataset from the given datasets,
 1) Need to create a Hive table with Complex data types, using the built-in functions in queries and perform 10 intuitive queries in dataset.

I have considered the zomato dataset to perform this task.

### Queries:

* Query1 :

To list the details of persons who have eye color as Blue.


* Query 2 :

To list the details of the top 10 heros published by 'Marvel Comics'



* Query 3 :

To display the maximum height based on the gender.



* Query 4:

To count the number of heros who are not fair but short.


* Query 5:

To display top 5 names of the heros by concatination of height and weight based on skin color 

* Query 6:

To display the average height and weight of the heros whose gender is not female and Alignment is good

* Query 7 :

To list the top 10 heros who have good physique.

Select * from dataset1 sort by Height,Weight limit 10;

* Query 8:

To display all the publishers whose name start with 'a'



* Query 9:

To list all the heros who have both the eye color and skin color as "blue"

* Query 10:

To display the heros who are less in weight but not females and name starts with 'A'.




### 2)Solr: Need to create a solr collection and then add the required field types to schema.xml. And then perform 10 intuitive queries in dataset with atleast 5 of them the nested queries. Also need to record the time taken for execution of these queries.

 ### Approach Followed:


Here the dataset should be updated(as column each) and i have attached the updated dataset in the 'source' folder of the code section of Lab1.

* Configuring the schema.xml file in solr:

  So after creating the core and collection, schema.xml file need to be updated(added) with the new field types(i.e, the columns of the dataset).

----------Screenshot of schema.xml

* After modifying the xml file, in documents section under the collection, we need to import the dataset. here is now it looks:

---------- documents section after loading the image and also the success page.

* Query1:

A query to display the restaurant with best customer satisfaction.

OnlineDelivery="Yes"and TableBooking="Yes" and DeliverNow="Yes"

* Query 2:

A query to list all the cuisines in Hyderabad which have 'Excellent' rating

City="Hyderabad" and Rating="Excellent"

* Query 3:

To list the restaurants and cuisines in 'Banjara Hills' which will deliver food.

OnlineDelivery:"yes" and Locality:"Banjara Hills"

* Query 4:

To get the list of the restaurants that come under Indian Cuisine.

Cuisines:"Indian"

* Query 5 :

To get the list of restaurants where we can reserve the tables in Hitech City,Hyderabad

City:"Hyderabad" and Locality:"Hitech City"

* Query 6 :

To get the top 15 costliest restaurants in "Singapore"

City:"Singapore"

sort ---      AverageCost desc
fl ---- RestauantName,RestaurantId,City,Address,Cuisines

* Query 6:

To get all the restaurants with good ratings but are inexpansive.



* Query 7:

To list the top 10 most famous restaurants:


* Query  8:

 Get the restaurant with best rating color sorted in descending order of Votes






























