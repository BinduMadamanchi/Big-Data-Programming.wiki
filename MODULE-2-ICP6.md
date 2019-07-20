## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim :
         Question-1:
         1) Import the dataset as a csv file and create data frames directly on import than create graph out of the data 
            frame created.
         2) Triangle Count
         3) Find Shortest Paths w.r.t. Landmarks
         4) Apply Page Rank algorithm on the dataset.
         5) Save graphs generated to a file

         Bonus :

         1) Apply Label Propagation Algorithm
         2) Apply BFS algorithm

## Technologies and Tools Used : 
       * IntelliJ IDEA

## Configurations :

I have modified the build.sbt with the required dependencies as follows:

1

## Datasets :

I have used the dataset given in the lesson plan from the below link:

[https://umkc.box.com/s/vaji06fsdw8bmajg3ndh62v2o1hqpqvv](https://umkc.box.com/s/vaji06fsdw8bmajg3ndh62v2o1hqpqvv)

## Task-1 :

### Question-1 : Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

For this i have downloaded the given dataset stations.csv and trips.csv already and saved them on my local. Then i have loaded it and then created the data frame. The code for loading it and creating a data frame is shown below :

2

### Question 2 : Triangle Count

Using the Triangle count algorithm, i have determined the number of triangles passing through each node in the graph.
This can be done using a count variable and the pre-defined function 'trianglecount'. The code for triangle count is as follows:

3

output -4

### Question 3 : Finding the Shortest Paths w.r.t. Landmarks

The shortest path with respect to the landmarks can be find using the built in function 'shortestpath.landmarks'. The code for this is as follows :

5

The following screenshots shows the shorest path with respect to the landmarks.

6

### Question 4: To Apply the Page Rank algorithm on the dataset.

PageRank (PR) is an algorithm used by Google Search to rank websites in their search engine results. PageRank is a way of measuring the importance of website pages. 
The code for the page rank algorithm is as follows :

7

### Outputs:

8

9

### Question 5: To Save the graphs generated to a file

The files with vertices and edges are saved in 2 different paths in the form of csv as shown below :

10

### Output :
 
Below are the output files which are saved at the specified path mentioned in the code.

11

12

## BONUS :

### Question : To apply the BFS algorithm.











