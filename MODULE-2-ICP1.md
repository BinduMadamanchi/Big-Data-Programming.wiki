## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim :

* To write a spark program using text data as input,with atleast two spark transformations and two spark actions for word count program.
* To write a spark program for secondary sorting in map reduce.
* Bonus : To write a spark program for character count using map reduce(by considering the input from the task-1).

## Tools & Technologies Used :

* Intellij IDE
* Scala Programming

## Configurations : 

I have updated the configurations(added the library dependencies) in build.sbt as shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/1.JPG?raw=true)

## Approach Followed :

### Question 1: To write a spark program using text data as input,with atleast two spark transformations and two spark actions for word count program.

Firstly i have created the new scala class which have the following code :

I have given the input as text file which have some group of words for the word count program. we could see type of the count specified in the regex as 'word count', and so it performs the total count of each word and will output the same into the mentioned output file. And the two transformations used here are the flatmap amd map. The two actions used are the foreach and take(). Also i have set the initial configurations and spark context.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/2.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/3.JPG?raw=true)

## Input :

For this code, i have the below input as input.txt as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/4.JPG?raw=true)

## Output :

 The output looks like as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/5.JPG?raw=true)

### Question 2 : To write a spark program for secondary sorting in map reduce.

I have created the scala class with the following code for secondary sorting in it :

Here in the secondary sorting, values are sorted in the reducer phase along with the keys in map reduce phase.Splitting of the file is done with the regex character ','.Then the mapping is performed after splitting the data. Then the partioning and sorting will be done using the two methods present in the code. Initially, grouping is done ased on the composite key and then sorting will be performed here.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/6.JPG?raw=true)

## Input :

The following input is supplied to the above program:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/7.JPG?raw=true)

## Output :

I received the output below as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/8.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/9.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/10.JPG?raw=true)


### Bonus Question : To write a spark program for character count using map reduce(by considering the input from the task-1).

Here the logic applied is same as the Question one. But the change comes in the regex syntax. In question 1, i have mentioned the wordcount. But here iam mentioning nothing, which means the character count will be performed by default.
By considering the input file given in the program, it will perform the character count in the file and then sends the output to the mentioned file.

The code for character count is as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/11.JPG?raw=true)

## Input :

The following input have been supplied to the above program : 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/12.JPG?raw=true)

## Output :

The character count displayed is as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP1/Documents/13.JPG?raw=true)


## Video Link :

[Video Link](https://drive.google.com/drive/folders/1CtyWTHfM4HYSkgAvZxixlNo3TbEzaIvD?usp=sharing)




 

