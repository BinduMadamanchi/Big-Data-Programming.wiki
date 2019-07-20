## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim :
         1) To import the dataset as a csv file and then to create a data frames directly 
         2) To Concatenate the chunks into the list and then convert to a DataFrame.
         3) To remove the duplicates
         4) Name Columns
         5) Output DataFrame
         6) Create vertices
         7) Show some vertices
         8) Show some edges
         9) Vertex in-Degree
         10) Vertex out-Degree
         11) Apply the motif findings.

## Technologies and Tools Used : 
       * IntelliJ IDEA

## Configurations :

  I have modified build.sbt by adding the required dependencies as follows : 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/1.JPG?raw=true)

### Question 1: Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

   For this i have downloaded the given dataset stations.csv and trips.csv and saved it on my local. Then i have loaded it and then created the data frame. The code for loading it and creating a data frame is shown below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q1_1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q1_2.JPG?raw=true)

### Question 2: To Concatenate the chunks into the list and then convert to a DataFrame.

For this, i have concatenated the two columns(lat and long) of stations.csv.
The code that i have written for this is as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q2_1.JPG?raw=true)

### Output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q2.JPG?raw=true)

### Question 3: To remove the duplicates

   I have used the distinct() function in the query to remove the duplicates. This will gives us only the unique values while creating the vertices.

 ![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q3.JPG?raw=true)

### Question 4: To Name the Columns

For this, i have changed the name of the columns in stations table from "Start Station" to "src" and "End Station" to "dst" as shown below in the queries.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q4.JPG?raw=true) 

### Question 5: To Output DataFrame

I have displayed the stations and trips dataframes using the show() function as shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q5_0.JPG?raw=true) 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q5_1.JPG?raw=true) 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q5_2.JPG?raw=true) 

### Question 6: To Create vertices

  I have created the vertices by taking the station.csv file and edges from the trips.csv file.
In order to create the vertices from station.csv, i have removed all the duplicates first by using the distinct() function.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q6.JPG?raw=true) 

### Question 7: Showing some vertices












