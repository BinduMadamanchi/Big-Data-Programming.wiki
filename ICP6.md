## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim : 1) To execute five queries on Books Dataset.
         2) To execute other five queries on Film Dataset.
         Bonus:
         To Perform fuzzy search,partial match and proximity search on given dataset or any existing dataset.

## Technologies and Tools Used : 
       * Cloudera
       * Terminal
       * Solr

## Features :
      Solr is generally used for real time indexing and full text searching. We can add the new datasets by creating the new cores and collections and then can run queries againist the datasets. 
      The datasets i have created are in csv format. By making changes to the schema.xml file, that particular dataset will be loaded into the solr.

The modified fields(some of the field names have been added as per the dataset) in the schema.xml are shown below : 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot7.JPG?raw=true)

The below is the screenshot to create a core and collection inorder to add the dataset :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot1.JPG?raw=true)

## Task-1 : To execute five queries on Books Dataset.

Query 1:

* Query to list all the rows where the author name is "Lloyd Alexander and the book name is "The Black Cauldron".

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot2.JPG?raw=true)

Query 2:

* Query to list all the rows where the the name of the book is "A game of Thrones" and which is in stock right now.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot3.JPG?raw=true)

Query 3:

Query to list all the rows with genre as "scifi" but not the fantasy.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot4.JPG?raw=true)

Query 4:

Query to list all the books with price range in between $4.99 to $6.99 and which are in stock right now .

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot5.JPG?raw=true)

Query 5:

Query to display all the books with series "A song of Ice and Fire".

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot6.JPG?raw=true)

## Task-2: To execute other five queries on Films Dataset.

For this task, i have created the 'filmset4' core and collection.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot.JPG?raw=true)

And then modified the schema.xml according to the column names of the films dataset and then saved it.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot7.JPG?raw=true)

Later i have added the dataset to documents section of the core 'filmset4' successfully as shown below.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot8.JPG?raw=true)

Query 1:

* Query to list all the films whose initial release date is in between  "2000-09-07 and 2019-01-01".

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot9.JPG?raw=true)

Query 2:

* Query to list all the films which has genre as "Thriller"

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot10.JPG?raw=true)

Query 3:

Query to list all the details of the film with name "Angel Eyes".

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot11.JPG?raw=true)

Query 4:

Query to list all the films directed by director with name="John Herzfeld".

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot12.JPG?raw=true)

Query 5:

Query to display all the films with initial release date as "2002-01-01".

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Screenshot13.JPG?raw=true)

## Bonus : 

Query on Proximity:

* To display all the films with the promximity as 3 for mentioned name.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Bonus-proximity.JPG?raw=true)

Query on matcha nd fuzzy search:

* To display all the films with the partial match(70%) and fuzzy search for the given initial release date:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP6/Documentation/Partial%20match%20and%20fuzzy%20search.JPG?raw=true)


## Video Link:

https://drive.google.com/drive/folders/1CtyWTHfM4HYSkgAvZxixlNo3TbEzaIvD?usp=sharing










