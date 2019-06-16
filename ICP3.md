## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 16**
## Instructor : Zeenat Tariq 

## Aim : The task here is to calculate the Matrix Multiplication of two matrices which are located in two different test files.

## Technologies Used : 
  * Cloudera
  * Intellij IDE
  * Java
  * Virtual Box

The approach i have followed is:

* Firstly i have updated the pom.xml file as below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP3/Documentation/pom-xml.JPG?raw=true)

* Here, we are taking two matrices from two different input text files named 'm' and 'n'. the matrix in 'm' is i*j dimension and the matrix from 'n' text file is of j*k dimension. Here j should be the same in order to perform multiplication operation on matrices. The tuples for the m matrix is (i,j,mij) and for matrix n, the tuples will be (j,k,njk).

* The input files for m and n matrix are attached below:

m-matrix:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP3/Documentation/Input-m.JPG?raw=true)

n-matrix:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP3/Documentation/Input-n.JPG?raw=true)

* The overall logic for matrix multiplication is present in 'MatrixMultiplication' class(about the mapper and reducer classes and detailed logic in 'MatrixMultiplicationMapper' and 'MatrixMultiplicationReducer' classes.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP3/Documentation/MatrixMultiplication%20class.JPG?raw=true)

* In Mapper phase or mapper class here, the whole data is divided into small blocks or tokens and key value pairs are formed as (i,k),(m,j,mij) and then this is supplied to reducer class.
   In Mapper phase key value pairs are formed as (i,k),(m,j,mij). These key-value pairs are passed to Reducer phase wherein this phase processes each key at a time

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP3/Documentation/mapper%20class.JPG?raw=true)

* In reducer phase or reducer class here, only one key is processed at a time. And finally for each key,it divides the values into the two lists 'm' and 'n'.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP3/Documentation/reducer%20class.JPG?raw=true)

* The final output that i got was as below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/ICP3/Documentation/Output1.JPG?raw=true)










