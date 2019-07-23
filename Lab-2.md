## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 
## Lab Assignment 2

## Aim: 
       Question 1:
       To implement MapReduce algorithm for finding Facebook common friends problem.
       Question 2:
       a)To Create  a  Spark  DataFrame  using  one  of  datasets and try  to  use  all  different StructType.
       b)Perform   10   intuitive   questions   in   Dataset   
       c)Perform any 5 queries in Spark RDD’s and Spark Data Frames. 
       Question 3:
       To perform Word-Count on Twitter Streaming Data using Spark. 
       Question 4:
       To perform page rank algorithm by considering one of the given datasets.

## Tools & Technologies used:

       * Intellij IDEA with scala plugin have been used to solve all the questions from this lab.


## Task 1: To implement MapReduce algorithm for finding Facebook common friends problem.

### Approach Followed:

* Given that facebook has a list of friends and given that friends can be bidirectional.They want to precompute the calculations in order to reduce the processing time by using the disk space they have.
So here iam asked to calculate the everyone's common friends once a day using map reduce by using the disk space.

When the following input is given to the map reduce algorithm :

 * 1 -> 2 3 4
 * 2 -> 1 3 4 5
 * 3 -> 1 2 4 5
 * 4 -> 1 2 3 5
 * 5-> 2 3 4

Then, it should generate the following output:

 * (1 2) -> (3 4)
 * (1 3) -> (2 4)
 * (1 4) -> (2 3)
 * (2 3) -> (1 4 5)
 * (2 4) -> (1 3 5)
 * (2 5) -> (3 4)
 * (3 4) -> (1 2 5)
 * (3 5) -> (2 4)
 * (4 5) -> (2 3)

For finding out the mutual friends,this can be known by the following 2 phases, the mapper and the reducer phases. 
In mapper phase, intially we are splitting each line based on " ".The main task of the mapper phase to generate the key value pairs for each line for the input provided.Here the slice method is used,based on which mapping happens.Now the generated key value pairs will be passed to the reducer phase.

The main task of the reducer phase is to group or aggregate the data based on the key values.Here i have also used the accumulator which is used to intersect the data and find the mutual friends.
This reducer phase will output us the aggregated friends list that is the mutual friends list as shown below output screenshots.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-1%20Output/1-0.JPG?raw=true)

Here, i had initially set the spark configuaration and the spark contexts, also the logger levels(as 'Error'). The above program will be taking the input from the specified input text file 'input.txt' and runs the mapper and reducer functions on that data. Then it stores the output that is generated from the reducer phase in a outfile file under directory 'Friendslist'.


### Configurations :

For this, i have modified the build.sbt by adding all the required dependencies as shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-1%20Output/1-sbt.JPG?raw=true)

### Input :

I have supplied the input in the format as shown below to the above program. 
The following input have been provided:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-1%20Output/1-1.JPG?raw=true)

### Output:

For the above input provided, the following output(with the list of mutual friends) have been generated:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-1%20Output/1-2.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-1%20Output/1-3.JPG?raw=true)

## Conclusion :

Scala needs less lines of code compared to map reduce and its execution is also fast.

## Task-2: To create a spark DataFrame using one of the given datasets, then to perform 10 intuitive questions,5 in RDD's.

### Dataset Used:

I have used the Kickstarter Projects dataset from the following link: 
https://www.kaggle.com/kemical/kickstarter-projects
 
### Approach Followed:

A) For first bit in task-2, Firstly i have downloaded the given dataset into the local and then loaded them and created a dataframe as shown in the code below.As mentioned, i have also used the different struct types for the kickstarter projects dataset.Also defined several struct types as shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/code1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/code2.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/code3.JPG?raw=true)

I have also created the views as shown above and then performed some SQL queries on that.

B) To perform 10 SQL queries on the used dataset:

### Query-1:
This query displays all the current projects that comes under food category.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/1-0.JPG?raw=true)

The above query displays the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/1-1.JPG?raw=true)

### Query-2:
This query displays all the music projects which are successful

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/2-0.JPG?raw=true)

The above query displays the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/2-1.JPG?raw=true)

### Query-3:
This query displays all the successful current projects in US

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/3-0.JPG?raw=true)

The above query displays the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/3-1.JPG?raw=true)


### Query-4:
This query displays all the projects that reached their goal

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/4-0.JPG?raw=true)

The above query displays the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/4-1.JPG?raw=true)

### Query-5:
This query displays all the projected that are cancelled.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/5-0.JPG?raw=true)

The above query displays the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/5-1.JPG?raw=true)

### Query-6:
This query displays all the categories that the projects fall into.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/6-0.JPG?raw=true)

The above query displays the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/6-1.JPG?raw=true)

### Query-7:
This query displays different types of currency being used in the projects and their count

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/7-0.JPG?raw=true)

The above query displays the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/7-1.JPG?raw=true)

### Query-8:
This query displays all the current projects under music category and which are failed

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/8-0.JPG?raw=true)

The above query displays the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/8-1.JPG?raw=true)

### Query-9:
This query displays all the current projects that comes under food category.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/9-0.JPG?raw=true)

The above query displays all the project Id and names of the support projects

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/9-1.JPG?raw=true)

### Query-10:
Join operation performed on two tables:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/10-0.JPG?raw=true)

The above query displays the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/10-1.JPG?raw=true)

C)  RDD queries

### Query-1 :
To display all the rows that come under music category
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/11-0.JPG?raw=true)
The following output have been displayed:
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/11-1.JPG?raw=true)

### Query-2:
To display the records which have reached the project goal
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/12-0.JPG?raw=true)
The following output have been displayed:
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/12-1.JPG?raw=true)

### Query-3:
To display the records of the projects which are successful
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/13-0.JPG?raw=true)
The following output have been displayed:
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/13-1.JPG?raw=true)

### Query-4:
To display the records which have collected funds greater than 5000
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/14-0.JPG?raw=true)
The following output have been displayed:
I did not get any data as there is no output matched.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/14-1.JPG?raw=true)

### Query-5:
To display the records which will list all the projects from US
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/15-0.JPG?raw=true)
The following output have been displayed:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/15-1.JPG?raw=true)

### Configurations:

I have modified the build.sbt by modifying the required dependencies as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-2%20Output/2-sbt.JPG?raw=true)

### Conclusion :
I have executed successfully the 10 sql queries along with 5 RDD queries which are successful but have taken a little more time as data is very large.


## Task-3: To perform Word-Count on Twitter Streaming Data using Spark.

### Approach Followed:

In order to collect the twitter streaming data or twitter data, we need to have twitter developer account which need to be verified and approved by the twitter once created by the user. It is the place from where we will be getting all the keys and tokens from the Apps -> Keys and tokens section as shown below through which we can collect the twitter data.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-3%20Output/twitter.JPG?raw=true)

So, after getting to this, with the help of the spark streaming API the twitter data can be streamed. Now this streaming data is passed on to the map and reduce functions, which will fing out the word count and will output the aggregated output.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-3%20Output/3-0.JPG?raw=true)

In the above code, we collected the data with the help of the hashtags and with a filter  " ", which is a default for the word count.Now word count is performed on this filtered data. And here Twitter4j is used for integration.TwitterUtils helps in streaming of the data.


### Configurations:

I have modified the build.sbt by adding the required dependencies as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-3%20Output/3-sbtfile.JPG?raw=true)


### Input :

This program will directly gets the twitter live streaming  data as input. This can be done by providing all the consumer keys and tokens in the run command as shown below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-3%20Output/3-run.JPG?raw=true)


### Output :

The sbt shell shell is used to run this program. And i have passed all the consumer keys and access tokens in run command from sbt shell and then executed the program.
It generates the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-3%20Output/3-1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-3%20Output/3-2.JPG?raw=true)


### Conclusion:

In output screenshots, we can see the time frame for this program. Its running smoothly from which we can tell the code for wordcount using map reduce is efficient. And wordcount for streaming data is successfully acheived.


## Task-4: To perform page rank algorithm by considering one of the given datasets.

### Approach Followed:

In this, i used the graphframes for creating the graph. In order to construct a graph,one requires edges and the vertices which can be finded out from given datasets with data frames.
Here are some of the code snippets:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-4%20Output/4-1.JPG?raw=true)

Firstly i has set the initial spark configurations and spark contextas shown above.
And then i have loaded the datasets and then created the dataframes from the given datasets as shown below.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-4%20Output/4-2.JPG?raw=true)

As mentioned, one needs vertices and the edges to construct a graph.The code for determining the vertices and edges is shown below.For this, we need id, src and dst fields.They are specified as shown below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-4%20Output/4-3.JPG?raw=true)

In above code, the groupid is named to id and the edges of group1 and group2 is named as the source and destination.

And now as we got both the vertices and edges, graph can be constructed from graphframe as below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-4%20Output/4-4.JPG?raw=true)

And now, using the built in function, we can find out the page rank as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-4%20Output/4-5.JPG?raw=true)

PageRank is an algorithm used by Google Search to rank websites in their search engine results. PageRank is a way of measuring the importance of website pages. Based on the weights of the page rank algorithms, search engine will be displaying the pages.

### Configurations:

I have modified the build.sbt by adding the required dependencies as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-4%20Output/4-0.JPG?raw=true)


### Input :

The csv files from the nashville-meet-up dataset are given as the input for constructing the dataframes and then the vertices and edges.

### Output :

The following output is generated when the above input is provided to the page rank algorithm.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-4%20Output/4-6.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-4%20Output/4-7.JPG?raw=true)

### Conclusion:

The graph has been successfully created with the help of the graphframes and calculated the page rank for both the vertices and the edges as shown above.The following is the root structure for the page rank algorithm.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Lab2/Documentation/Question-4%20Output/4-structure.JPG?raw=true)

### B) 
GraphX is the Spark API for the creation of the graphs.
The GraphX API enables users to view data both as graphs and as collections (i.e., RDDs) without data movement or duplication.It can also be used for data-parallel computation in one system with a single composable API.But inorder to draw a graph, we require both the vertices and edges and where we will have 3 main fields that are id, src, dst. Using this GraphX API, we can develop efficient programs with high speed.

## References:

http://ampcamp.berkeley.edu/6/exercises/graph-analytics-with-graphx.html
https://medium.com/@harinilabs/day-6-realtime-tweets-analysis-using-spark-streaming-with-scala-10a9937aae57
https://medium.com/@mrpowers/adding-structtype-columns-to-spark-dataframes-b44125409803
Previous Icps from class
Lecture slides

## Video Link:

[https://drive.google.com/open?id=1DvMODVXyKl8ruIWETZVbqFZ_gmmf_rlT](https://drive.google.com/open?id=1DvMODVXyKl8ruIWETZVbqFZ_gmmf_rlT)

