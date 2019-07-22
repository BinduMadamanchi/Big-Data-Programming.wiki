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

       * Intellij IDEA with scala plugin is used to work on all the questions in this lab.


## Task 1: To implement MapReduce algorithm for finding Facebook common friends problem.

* Given that facebook has a list of friends and given that friends can be bidirectional.They want to precompute the calculations in order to reduce the processing time by using the disk space they have.
So here iam asked to calculate the everyone's common friends once a day using map reduce by using the disk space.

When the following input is given to the map reduce algorithm :

1 -> 2 3 4
2 -> 1 3 4 5
3 -> 1 2 4 5
4 -> 1 2 3 5
5-> 2 3 4

Then, it should generate the following output:

(1 2) -> (3 4)
(1 3) -> (2 4)
(1 4) -> (2 3)
(2 3) -> (1 4 5)
(2 4) -> (1 3 5)
(2 5) -> (3 4)
(3 4) -> (1 2 5)
(3 5) -> (2 4)
(4 5) -> (2 3)

### Approach Followed:

### Input :

I have supplied the given input in the question to the above program. the input have been provided in the below format:

1-1

### Output:

For the above input provided, the following output have been generated.

