## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 16**
## Instructor : Zeenat Tariq 

## Aim : To know how Hadoop MapReduce and Hadoop Distributed File System (HDFS) works, to count the frequency of the words and to count the frequency of odd numbers and even numbers in the given inputs using Map Reduce algorithm.

## Technologies Used : 
  * Cloudera
  * Intellij IDE
  * Java
  * Virtual Box

## Task 1: To Count the frequency of the given words in the given input using Map Reduce

Map Reduce first splits the input files into blocks and then operates in the form of key value pairs. It have two functions mainly the Mapper and the reducer.
Mapper maps input key/value pairs to a set of intermediate  key/value pairs. Maps are individual tasks which transforms input records into the intermediate records.
Reducer reduces a set of intermediate values which share a key to a smaller set of values. It performs the following three tasks: Shuffle, Sort and reduce. I have used the Intellij IDE for running my wordcount Java program. Then from the run menu drop down, i have selected the edit parameters tab and then mentioned the input file name and the output file name where the output need to be stored. 
The input that i have given to my wordcount program is:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP2/Documentation/Input1.JPG?raw=true)

It have generated the following output:
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP2/Documentation/Output1.JPG?raw=true)

## Task 2: The task is to count the frequency of the odd numbers and the even numbers in the given input file using Map Reduce algorithm.

The procedure that i have followed is same as above.the input file that i have given to my map reduce is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP2/Documentation/Input2.JPG?raw=true)

It have generated the following output:

![](![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP2/Documentation/Output2.JPG?raw=true))

## Bonus Task: By considering the usecase1, to count the frequency of the characters in the given input file using the Map Reduce.

I have given the following input file:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP2/Documentation/Input3.JPG?raw=true)

It have generated the following output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP2/Documentation/Output3.JPG?raw=true)

I have modified the pom.xml file in Intellij IDE.  I have done this in order to run my program program locally without configuring hadoop environment on my own machine. 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP2/Documentation/pom.JPG?raw=true)












