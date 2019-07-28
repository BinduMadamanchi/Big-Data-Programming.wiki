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



## Approach Followed:

Firstly i have created the RDD on the given dataset that is the Adult.csv. And the RDD with a labeled point is given as input to the above code.I have renamed the age field as the label.
secondly i had splitted the data into training data and the testing data. And then i have fitted the model to the test data at last, which will gives us the accuracy of the classifier model.

### Output:

The accuracy of the model will be given as the output as follows:




## Question 2: Decision Trees

Decision Tree algorithm belongs to the family of supervised learning algorithms. Unlike other supervised learning algorithms, decision tree algorithm can be used for solving regression and classification problems too.

The code for the decison trees is as follows:



### Approach Followed:

Firstly we will be settig the best attribute of the dataset as the root of the tree.Secondly we split the training data into the subsets such that each subset contains data with the same value for an attribute.
Then we will be repeating these 2 steps(recursive) until we find out the root node in all branches of the data in order to maximize the information gain at a tree node.
After running the above decision tree code on the testing data(that is fitting the model), the accuracy of the classifier is generated as the output.

### Output:





### Random Forest:
Random forests are an ensemble learningmethod forclassification,regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees.


## Task-2 :CLUSTERING

### Question-4: K-Means

K-means clustering aims to partition n observations  into k clusters in which each observation belongs to  the cluster with the nearest mean, serving as a  prototype of the cluster.
Here firstly the diabetics csv file is loaded and then RDD is created on it.Also a vector is created based on the feature columns.Now a model is tranined by using the training data.
And now this is tested on the testing data as shown below.



### Output:

Finally the Cluster centers are made and shown as below:





## Task-3: Regression

### Question-1: Linear Regression



### Dataset Used:

[https://archive.ics.uci.edu/ml/datasets/Automobile](https://archive.ics.uci.edu/ml/datasets/Automobile)








