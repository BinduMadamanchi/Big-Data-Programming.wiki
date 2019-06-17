## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim : The task here is to write the queries for creating Hive tables and to perform operations on both of the following usecases:
  * Petrol Data.txt
  * Olympic Data.txt
## Also to split the Olympic and Petrol Data and to perform some join by using where clause(Bonus)

## Technologies and Tools Used : 
  * Cloudera
  * Terminal

 The approach that i have followed is,firstly i have created the table for petrol data and then loaded the data from petrol.txt file as below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output1.JPG?raw=true)

* The following commands after loading the data shows the amount of the petrol in volume sold by the each distributer:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output2.JPG?raw=true)

* The following query shows top 10 distributed sellers of petrol by volume and amount of the petrol sold by them individually in descending order:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output3.JPG?raw=true)

* These are the top 10 distributers who have sold the less volumes of petrol:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output4.JPG?raw=true)

* This query displays the volume difference of greater than 500 along with the year( who have the difference):

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/petrol%20data.self%20query.JPG?raw=true)

After that, i have created the table for Olympic data and then loaded the data as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output5.JPG?raw=true)

The following are the operations that are performed on the olympic table and the data:

* The below query shows the total number of medals won by each country in terms of "Swimming":

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output6.JPG?raw=true)

* This query shows the number of the medals won by country "India" year wise:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output7.JPG?raw=true)

* This query shows the number of the medals won by country along with the name:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output8.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output9.JPG?raw=true)

* This query shows the number of gold medals won by each country along with the name:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output10.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output11.JPG?raw=true)

* This query shows the countries which got medals for " Shooting" along with yearwise classification: 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output12.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output13.JPG?raw=true)

### Bonus task: 

Here, i have splitted the petrol.txt data into two tables split 1 and split 3:  The queries are as follows:

* This is the query for creating split1 table:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output14.JPG?raw=true)

* This is the query for creating split3 table:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output15.JPG?raw=true)

* And then performed the left outer join using where clause:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output16.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP4/Documentation/Output17.JPG?raw=true)





