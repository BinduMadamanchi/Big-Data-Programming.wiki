## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim :
         Question-1:
         a) Naïve Bayes
         b) Decision Tree
         c) Random Forest

         Question-2:
         a) K-means
 
         Question-3:
         a) Linear Regression
         b) Logistic Regression

         

## Technologies and Tools Used : 
       * PySpark.
Pyspark has the Machine Learning API in Python and Apache Spark has the Machine Learning API called MLlib. I have used these to complete the given tasks.

## Configurations :

* Here Python 2.7.0 is the prerequisite for installing Pycharm.
* Then i installed the spark also.Also set all the path variables for both python and spark.
* I have also setup the winutils in C folder by copy pasting the winutils.exe file into the bin folder.
* Then installed the pip and all the required configurations in Pycharm.

### Task-1:

### Question 1: Naive Bayes

This is one of the classification algorithm based on Bayes theorem.
This algorithm assumes that the presence of a particular feature in a class is unrelated to the presence of any other features present.

### Dataset Used:

For this i have used the adult dataset from the below link:

[https://archive.ics.uci.edu/ml/datasets/Adult](https://archive.ics.uci.edu/ml/datasets/Adult)

The code that i have used on the above dataset is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/1.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/2.JPG?raw=true)

## Approach Followed:

Firstly i have created the RDD on the given dataset that is the Adult.csv. And the RDD with a labeled point is given as input to the above code.I have renamed the age field as the label.
secondly i had splitted the data into training data and the testing data. And then i have fitted the model to the test data at last, which will gives us the accuracy of the classifier model.

### Output:

The accuracy of the model will be given as the output as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/3.JPG?raw=true)

## Question 2: Decision Trees

Decision Tree algorithm belongs to the family of supervised learning algorithms. Unlike other supervised learning algorithms, decision tree algorithm can be used for solving regression and classification problems too.

The code for the decison trees is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/4.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/5.JPG?raw=true)

### Approach Followed:

Firstly we will be settig the best attribute of the dataset as the root of the tree.Secondly we split the training data into the subsets such that each subset contains data with the same value for an attribute.
Then we will be repeating these 2 steps(recursive) until we find out the root node in all branches of the data in order to maximize the information gain at a tree node.
After running the above decision tree code on the testing data(that is fitting the model), the accuracy of the classifier is generated as the output.

### Output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/6.JPG?raw=true)

### Random Forest:
Random forests are an ensemble learningmethod forclassification,regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees.


## Task-2 :CLUSTERING

### Question-4: K-Means

K-means clustering aims to partition n observations  into k clusters in which each observation belongs to  the cluster with the nearest mean, serving as a  prototype of the cluster.
Here firstly the diabetics csv file is loaded and then RDD is created on it.Also a vector is created based on the feature columns.Now a model is tranined by using the training data.
And now this is tested on the testing data as shown below.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/7.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/8.JPG?raw=true)

### Output:

Finally the Cluster centers are made and shown as below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/9.JPG?raw=true)

## Task-3: Regression

### Question-1: Linear Regression

Here in the Linear regression based on the information provided, the goal is to come up with a model to predict median value of a given data in the area.
Scatter matrix is a great way to roughly determine if we have a linear correlation between multiple independent variables.

### Dataset Used:

[https://archive.ics.uci.edu/ml/datasets/Automobile](https://archive.ics.uci.edu/ml/datasets/Automobile)

### Approach Followed:

Here the regression will be performed on the given data automobile.csv. The maximum number of iterations given here are 10 and now transformation is performed on this data.Now this model is fitted on the test data.
The generated output have the number of iterations ran, residuals and RMSE.
The code for linear regression is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/10.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/11.JPG?raw=true)

### Output:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/12.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/13.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/14.JPG?raw=true)

### Question-2: Logistic Regression 

### Dataset Used:

[https://archive.ics.uci.edu/ml/datasets/Automobile](https://archive.ics.uci.edu/ml/datasets/Automobile)

### Approach Followed:

It uses the logistic function to model a binary dependent variable, altough many more complex extensions exist.
Now the logistic regression is run on fitted data first and then the test data. The data that is used here from the above csv file.
The code for logistic regression is as follows:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/15.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/16.JPG?raw=true)

### Output:

The output of this code generates the coefficients,multinomial coefficients and multinomial intercepts.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/SPARK%20MODULE-2/ICP7/Documentation/17.JPG?raw=true)







