## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim : 
         1) To create a data framesdirectly on import by importing the data frame.
         2) Then saving that data to the file.
         3) To check for the Duplicate records in the dataset.
         4) To apply the Union operation on the dataset and then ordering the output by CountryName alphabetically. 
         5) To use the Groupby Query based on treatment.

## Technologies and Tools Used : 
       * IntelliJ with scala plugin to execute the SQL Context Queries.
     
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
The output i got is as below. Actually there is No duplicates in the given dataset and so it havent shown any duplicates.

6

### Task-4: To apply the Union operation on the dataset and then ordering the output by CountryName alphabetically.



### Task-5: To use the Groupby Query based on treatment.



