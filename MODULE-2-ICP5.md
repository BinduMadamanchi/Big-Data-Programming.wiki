## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim :
         Task-1:

         1) To import the dataset as a csv file and then to create a data frames directly 
         2) To Concatenate the chunks into the list and then convert to a DataFrame.
         3) To remove the duplicates
         4) To Name the Columns
         5) To Output the DataFrame
         6) Creating the vertices
         7) Showing the vertices
         8) Showing the edges
         9) Vertex in-Degree
         10) Vertex out-Degree
         11) Applying motif findings.

         BONUS:

         1) Vertex degree
         2) what are the most common destinations in the dataset from location to location.
         3) what is the station with the highest ratio of in degrees but fewest out degrees. 
         4) Save graphs generated to a file.

## Technologies and Tools Used : 
       * IntelliJ IDEA

## Configurations :

  I have modified build.sbt by adding the required dependencies as follows : 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/1.JPG?raw=true)

## Task-1:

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

### Question 7: Showing the vertices
   
      The vertices can be displayed using the show() function as shown below.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q7.JPG?raw=true)

### Question 8: Showing the edges

 The edges for the trips.csv file can be shown using the show() function as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q8.JPG?raw=true)

### Question 9: Vertex in-Degree
 
   The In degree refers to count of arcs it will be incidenting to and the Vertex in-Degree refers to the total number of arcs directed towards the vertex.  
The code for the in-degree is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q9.JPG?raw=true)

### Question 10: Vetex out-degree

   The out-degree refers to the number of arcs it will be incidenting from and the Vertex out-Degree refers to the total number of arcs directed away from the vertex.
The code for the vertex out-degree is as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q10_0.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q10.JPG?raw=true)

### Question 11: Applying motif findings
 
    Actually the motif findings is a search for structural  pattern  in a graph. Motifs can be displayed using the function motifs.show(). The code is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q11_0.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/q11.JPG?raw=true)

## BONUS 

### Question 1: Vertex degree
       
  The below code gives us the combination of in-degree and out-degree(degree) of the each and every vertex.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/bonus%20q1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-/ICP5/Documentation/bonus%20q_1.JPG?raw=true)

### Question 2: what are the most common destinations in the dataset from location to location.
 
   Below is the query that i have used to display the top3 common destinations.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/bonus%20q2.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-/ICP5/Documentation/bonus%20q_2.JPG?raw=true)

### Question 3: what is the station with the highest ratio of in degrees but fewest out degrees.

    Firstly i have performed the join operation on the in-degree and the out-degree and then the order by is performed twice to get the desired result.

The queries for this is shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/bonus%20q3.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-/ICP5/Documentation/bonus%20q_3.JPG?raw=true)

### Question 4: To Save the graphs generated to a file.

Below are the queries that i used to save the generated graphs to local machine.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP5/Documentation/bonus%20q4.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-/ICP5/Documentation/bonus%20q_4_1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-/ICP5/Documentation/bonus%20q_4_2.JPG?raw=true)

### Video Link:

[ICP5 Video Link](https://drive.google.com/open?id=1DvMODVXyKl8ruIWETZVbqFZ_gmmf_rlT)





 






    










    



  
 












