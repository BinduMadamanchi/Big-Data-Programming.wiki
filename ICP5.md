## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim : 1) Using Sqoop to import and export mySQL tables to HDFS
         2) To Create Hive Tables using HQL Script and then using the Sqoop to import and export tables 
            to the realational db.
         3) To perform atleast 3 queries from the databases.

## Technologies and Tools Used : 
       * Cloudera
       * Terminal
       * mySQL
       * Sqoop
       * Hive

## Task-1: To import and export mySQL tables to HDFS using sqoop.

For this, firstly i have installed the sqoop and the mySQL connector from the following website, following the instructions given in it.The link is as follows:

"https://www.tutorialspoint.com/sqoop/sqoop_installation.htm"

[Link for Installation guidelines](https://www.tutorialspoint.com/sqoop/sqoop_installation.htm)

Following the above instructions i have installed sqoop and mySQL connector from official website and then moved them to appropriate locations using the commands from the terminal.

I have used the scoop, which is used for transferring the data from relational database to mySQL and to Hive for the given tasks.

 Initially i have started the mySQL from the terminal. Then created a table,inserted the values in mySQL.
Later using the import command from terminal, data is transferred from mySQL to HDFS.At the same time from HDFS to mySQL, i have created the table manually in mySQL with matching parameters and by using the export command,data should be transferred.
Below are the steps that i have clearly followed.

* Initially i have created a new database in mySQL for this task:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot1.JPG?raw=true)

* Then created a tables named "nutri & nutri1", inserted values into it and then displayed it(Followed the same procedure for nutri1).

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot2.JPG?raw=true)

* And i have used the import command from cloudera terminal to import the tables into HDFS.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot3.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot4.JPG?raw=true)

* Then i have used the '-ls' command to list all those that are present in HDFS. There we can see the table 'nutri & nutri1' being imported into HDFS.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot5.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot6.JPG?raw=true)
   
* Then i have created a text file named 'a' with some rows of data in it on cloudera desktop. I have loaded it into HDFS. Then by using the export command from cloudera terminal i have exported the data into mySQL with the table name as 'a'.

* Here we can see the data being exported into mySQL using the select statement.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot8.JPG?raw=true)

## Task-2: To Create Hive Tables using HQL Script and then using the Sqoop to import and export tables to the realational 
            db.
 
* Here i have created a table named 'a1' in hive. Now i want to export this to MySQL with name as 'a'. So i have used the following export command from cloudera terminal:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot10.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot11.JPG?raw=true)

* Now that we can see the table being exported to mySQL from Hive:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot9.JPG?raw=true)

* Now i want to import the data from mySQL to HIVE:

  For this firstly i have created a table in mySQL named 'b'.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot12.JPG?raw=true)

* Then i have inserted some data into the table 'b' as shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot13.JPG?raw=true)

* Then i have used the import command from the ppt to import the table data('b') from mySQL to HIVE.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot14.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot15.JPG?raw=true)

* Then we can see that the table has been imported to HIVE. I have displayed that table 'b' in hive as shown below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot16.JPG?raw=true)

## Task-3: To perform atleast 3 queries from the databases.

* To acheive this task,Initially Data is loaded into mySQL and then imported into Hive.

* Firstly i have created a table named 'c' in mySQL and then loaded the data from shakespear.txt file into this table as shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot17.JPG?raw=true)

* Now by using the import command from cloudera terminal, i have sent this data into HIVE as shown below: 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot18.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot19.JPG?raw=true)

* We can see that now in Hive using select statement:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot20.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot21.JPG?raw=true)

## Query 1:

A Query to compute and analyse the statistics of table 'c':

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot22.JPG?raw=true)

* Query 2:

Query to compute the number of words in the table 'c': 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot23.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot24.JPG?raw=true)

* Query 3:

The third one is the regex query, which is to make the words between the Prince and farewell to null(i.e./ the words are replaced by '' the empty string.) as shown below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP5/Documentation/Screenshot25.JPG?raw=true)

## Video Link:

https://drive.google.com/drive/folders/1CtyWTHfM4HYSkgAvZxixlNo3TbEzaIvD?usp=sharing








