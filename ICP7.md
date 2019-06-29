## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

### Aim : To create a keyspace of our choice and then performing some queries on the tables created in Cassandra.

### Data Set Used:

I have used the recipes and the employee datasets from the following link.

https://umkc.box.com/s/nvp8gmyxg6ina8txhxr4zc1asmqxfawm

### Approach:

Firstly i have installed the python on my machine which is the prerequisite to install the cassandra on the windows system.
Also jdk is a prerequisite for this.After installing the python version 2.7.0, i have configured the java path in the environment varialbles under system variables.
Then i have installed the cassandra on windows platform. I have started the cassandra interface by giving 'cassandra' command on the terminal. And later opened the another command prompt line and have given the command 'cqlsh' then given the cql queries to create tables, copy the data sets, then to retreive the data as follows:

* I have created the keyspace using the following command :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/1.PNG?raw=true)

Then i have created the employee table with the name 'employee_1' and loaded or copied the data into the employee_1 table from the desktop by giving the following commands:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/2.PNG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/3.PNG?raw=true)

This is the data of the employees that have been copied into the cassandra from dataset.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/4.PNG?raw=true)

### Question 1 : To display the employee details like empno,ename,jobtitle,and hiredate of employee from Employee table.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/5.PNG?raw=true)

### Question 2: This query is used to display the employee names who are working as clerks.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/6.PNG?raw=true)

### Question 3: Display the names of all employees who have joined on 17 December 1980.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/7.PNG?raw=true)

### Question 4: This query helps in displaying the employee names and annual salaries of employees


![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/8.PNG?raw=true)

### Question 5: This query displays all the departments along with their numbers whose department number is greater than 20.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/9.PNG?raw=true)

### Bonus Question:
For bonus, I chose recipes dataset and performed few queries on it. The first two screesnhots depicts creation and copying of data from csv file into cassandra table. 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/10.PNG?raw=true)



![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/11.PNG?raw=true)


Query1: This query displays all the recipes within the table.
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/12.PNG?raw=true)

Query2: List all the columns with recipe lasagna
![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP7/Documentation/13.PNG?raw=true)

Video Link :

[ICP 7 Video Link](https://drive.google.com/open?id=1CtyWTHfM4HYSkgAvZxixlNo3TbEzaIvD)


 