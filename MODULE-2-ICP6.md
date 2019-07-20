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

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/1.JPG?raw=true)

## Datasets :

I have used the dataset given in the lesson plan from the below link:

[https://umkc.box.com/s/vaji06fsdw8bmajg3ndh62v2o1hqpqvv](https://umkc.box.com/s/vaji06fsdw8bmajg3ndh62v2o1hqpqvv)

## Task-1 :

### Question-1 : Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

For this i have downloaded the given dataset stations.csv and trips.csv already and saved them on my local. Then i have loaded it and then created the data frame. The code for loading it and creating a data frame is shown below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/2.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/2_1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/2_2.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/2_3.JPG?raw=true)

### Question 2 : Triangle Count

Using the Triangle count algorithm, i have determined the number of triangles passing through each node in the graph.
This can be done using a count variable and the pre-defined function 'trianglecount'. The code for triangle count is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/3.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/4.JPG?raw=true)

### Question 3 : Finding the Shortest Paths w.r.t. Landmarks

The shortest path with respect to the landmarks can be find using the built in function 'shortestpath.landmarks'. The code for this is as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/5.JPG?raw=true)

The following screenshots shows the shorest path with respect to the landmarks.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/6.JPG?raw=true)

### Question 4: To Apply the Page Rank algorithm on the dataset.

PageRank (PR) is an algorithm used by Google Search to rank websites in their search engine results. PageRank is a way of measuring the importance of website pages. 
The code for the page rank algorithm is as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/7.JPG?raw=true)

### Outputs:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/8.JPG?raw=true)

we can also find the weights as shown below(last column):

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/pagerankWeight.JPG?raw=true)

### Question 5: To Save the graphs generated to a file

The files with vertices and edges are saved in 2 different paths in the form of csv as shown below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/saving.JPG?raw=true)

### Output :
 
Below are the output files which are saved at the specified path mentioned in the code.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/9.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/10.JPG?raw=true)

## BONUS :

### Question : To apply the BFS algorithm.

Breadth First Search for a graph is similar to Breadth First Traversal of a tree. The only catch here is, unlike trees, graphs may contain cycles, so we may come to the same node again. To avoid processing a node more than once, we use a boolean visited array. For simplicity, it is assumed that all vertices are reachable from the starting vertex.
The code for BFS is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/11.JPG?raw=true) 

### Output :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP6/Documentation/12.JPG?raw=true)

## Video Link :

[https://drive.google.com/open?id=1DvMODVXyKl8ruIWETZVbqFZ_gmmf_rlT](https://drive.google.com/open?id=1DvMODVXyKl8ruIWETZVbqFZ_gmmf_rlT)











