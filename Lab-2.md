## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 
## Lab Assignment 2

## Aim: 
       1) To implement MapReduce algorithm for finding Facebook common friends problem.
       2) To create a spark DataFrame using one of the given datasets, then to perform 10 intuitive questions,5 in RDD's.
       3) To perform Word-Count on Twitter Streaming Data using Spark. 
       4) To perform page rank algorithm by considering one of the given datasets.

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
       
### Approach Followed:


### Configurations:


### Input




## Task-3: To perform Word-Count on Twitter Streaming Data using Spark.

### Approach Followed:

In order to collect the twitter streaming data or twitter data, we need to have twitter developer account. It is the place from where we will be getting all the keys and tokens from the Apps -> Keys and tokens section.


### Configurations:

I have modified the build.sbt by adding the required dependencies as follows :

3-sbtfile


### Input :

This program will directly gets the twitter live streaming  data as input. This can be done by providing all the consumer keys and tokens in the run command as shown below :

3-run


### Output :

The sbt shell shell is used to run this program. And i have passed all the consumer keys and access tokens in run command from sbt shell and then executed the program.
It generates the following output:



### Conclusion:
