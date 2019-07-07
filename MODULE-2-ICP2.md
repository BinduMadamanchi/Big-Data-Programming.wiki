## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

### Aim : 

* To perform Merge sort algorithm in spark using map reduce.
* To perform Breadth First Search in Graph in spark.

## Tools & Technologies Used :

* Intellij IDE
* Scala Programming

## Configurations : 

I have updated the configurations(added the library dependencies) in build.sbt as shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/1.JPG?raw=true)

## Approach Followed :

### Question 1: To perform Merge sort algorithm in spark using map reduce.

Merge sort algorithm follows divide and conquer type of mechanism. 
Firstly, it divides the given input array into two halves,calls itself for the two halves and then merges the two halfs which are already sorted.
In the code, the merge() function is used to merge both the halves.The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.

The code with the above two functions is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP2/Documentation/1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP2/Documentation/2.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP2/Documentation/3.JPG?raw=true)

## Input :

The following array has been given as input to merge sort algorithm:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP2/Documentation/4.JPG?raw=true)

## Output :

The merge sort algorithm retuens the folloing output with the elements sorted in ascending order as showm below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP2/Documentation/5.JPG?raw=true)

### Question 2 : To perform Breadth First Search in Graph in spark.

In Breadth First search, firstly it traverses through one level of the children nodesand then traverses through the level of grand children nodes and so on.
And in this approach, the visited node is marked as 'Visited'.so it avoides these visited nodes while it is traversing for next time. I had set the Initial configurations and the spark contexts as shown below in the code.Here a graph is given in the form of lists.Here the input graph is given in the form of list as shown below. The list is immutable sequence of elements in the form of linked list.The total will be passed as flat map in BFS0 function.'FilerNot' method filters all the visited nodes out. The code snippets for this is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP2/Documentation/6.JPG?raw=true)

## Input :

The data from the graph has been given as input in the format below :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP2/Documentation/7.JPG?raw=true)

## Output :

The Breadth First Search algorithm generates the following output in the form of lists as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP2/Documentation/8.JPG?raw=true)

## Video Link :

[Video Link for this ICP](https://drive.google.com/drive/folders/1CtyWTHfM4HYSkgAvZxixlNo3TbEzaIvD?usp=sharing)



