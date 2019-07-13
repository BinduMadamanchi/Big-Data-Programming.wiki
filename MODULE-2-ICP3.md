## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim : 
         ### Question 1:
         1) To create a data framesdirectly on import by importing the data frame.
         2) Then saving that data to the file.
         3) To check for the Duplicate records in the dataset.
         4) To apply the Union operation on the dataset and then ordering the output by CountryName alphabetically. 
         5) To use the Groupby Query based on treatment.

         ### Question 2:

         1) To apply the queries related to joins and Aggregate functions.
         2) A query to fetch 13 row from the dataset.        

## Technologies and Tools Used : 
       * IntelliJ with scala plugin to execute the SQL Context Queries.

## Configurations :

    I have modified the build.sbt as shown below :

15
     
## Question 1:

### Task-1: To create a data frames directly on import by importing the data frame.

  I have considered the given dataset named "survey.csv" for this ICP and then created the data frame. 
The code for creating and loading the dataframe is as shown below :

1

### Task-2: Saving the data to the file.

 And the above loaded file is saved into the local system by using the 'save()' function.as shown below.

4

### Output:

 And the output is successfully loaded into the local path as mentioned in the code(Desktop -> savedFile). It looks like as follows:

3

2


### Task-3: To check for the Duplicate records in the dataset.

The duplicates in the dataset can be found by using the below query:

5


The Logic i have used for this is the count function(count(*) > 1). 
The output i got is as below. Actually there is no duplicates in the given dataset,so it havent shown any duplicates.

6

### Task-4: To apply the Union operation on the dataset and then ordering the output by CountryName alphabetically.

Here, the column number of '13' is chosen which has either YES or NO. Initially, the entire table is selected and the condition 'C13 is YES' and 'C13 is NO' are checked which is then ordered by the countryname, whose column number is '3'
The code and the query looks as follows :

7

## Out

And the output is successfully loaded into the local path as mentioned in the code(Desktop -> savedUnionOutput). It looks like as follows:

8

9

And the output in the console window looks as follows:

10

### Task-5: To use the Groupby Query based on treatment.

Here c7 column is considered as the treatment in the query.
Initially C7 is selected from the table with the count and then the group by is performed based on the treatment.
The query looks as follows from the screenshot below:

11

### Output :

12

Also the output will be saved on the desktop with the name specified.

## Question 2 :

### Task-1 : To apply the queries related to joins and Aggregate functions.

Generally join will be performed on the two tables weather it is a self, left upper or Right upper join. So, inorder to perform join operation on the given dataset, i have considered and loaded the same table 'survey' twice(with names survey1 and survey2.
Join operated is performed by using the common column data from both of the tables. Here i have selected all the columns after performing the join operation. The condition i have used for joining the tables is 's1.c3=s2.c3'.

13

### Output :

The following screenshot shows the output for the Join operation :

14

### Task-2 : A query to fetch 13 row from the dataset.

The below query in the code shows how to retrieve the 13th row :

16


## Output :

The 13th row that is displayed as output is shown in below screenshot :

17

## Video Link :






