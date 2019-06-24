## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim :


## Task-III : By considering one of the dataset from the given datasets,
 1) Need to create a Hive table with Complex data types, using the built-in functions in queries and perform 10 intuitive queries in dataset.

I have considered the zomato dataset to perform this task.

### Queries:

This is to display the zomato table from Hive:

select * from zomato; 
CREATE TABLE zomato (RestaurantID INT,RestaurantName STRING,Address STRING,Location STRING,City STRING,CountryCode INT,
Longitude INT, Latitude INT,Cuisines STRING,TableBooking STRING,OnlineDelivery STRING,DeliverNow STRING,OrderMenu STRING,
AverageCost INT,Currency STRING,PriceRange INT,AggregateRating STRING,RatingColor STRING,Rating STRING,Votes INT)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ‘,’ stored as textfile;

2) hadoop fs –copyFromLocal /home/user/data/weather/2012.txt --.xlxs

3)LOAD DATA INPATH ‘hdfs:/data/2012.txt’ INTO TABLE zomato;

### Queries:

* Query1 :

To list all the cuisines in Hyderabad which have 'Excellent' rating.

select Cuisines from zomato where Address.City="Hyderabad" and Rating="Excellent";

* Query 2 :

To list all the restaurant names in Bangalore which all have maximum overall rating.

select RestauantName from zomato where City="Bangalore" and AggregateRating= (select max(AggregateRating) from zomato where City="Bangalore");

* Query 3 :

To list restaurant names and cuisines in 'Banjara Hills' which will deliver food.

select RestaurantName from Zomato where OnlineDelivery="yes" and Locality="Banjara Hills";

* Query 4:

select RestaurantName,Cuisine from zomato where PriceRange>2 and PriceRange<4;

* Query 5:

select * from zomato order by cuisines,AverageCost,PriceRange; 

* Query 6:

Select RestaurantName, address.address, address.city, AverageCost from zomato order by AverageCost desc limit 10;

* Query 7 :

select RestaurantName, address.address, address.city, AverageCost,Cuisines from zomato where table_booking = "Yes" and policy.online_delivery="Yes" and policy.delv_now="Yes";

* Query 8:

To display top 10 restaurants:

select * from zomato group by AverageRating sort by AverageRating desc limit 10;

* Query 9:

select RestaurantName,Cuisine where (Currency="Dollar($)" and PriceRange>3) sort by RatingColor;

* Query 10:
To know the average rating of the restaurants grouped by cuisines.

select avg(AverageRating),count(RestaurantName) from zomato where cuisine="Italian- Pizza" //(group by cuisines)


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

AverageCost:[20 TO 1000] and Rating="Excellent"
fl ---- RestauantName,RestaurantId,City,Address,Cuisines

* Query 7:

To list the top 10 most famous restaurants:

raw query parameters: join=true&join.field=RestaurantName
wt: json
tick indent
tick facet
facet.field:RestaurantName
then execute

* Query 8 :






























