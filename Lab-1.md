## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim :

Task 1:

 Splitting  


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






























