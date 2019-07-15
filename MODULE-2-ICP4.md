## **Name : Naga Bindu Madamanchi**
## **Student ID : 16273070**
## **Class ID : 15**
## Instructor : Zeenat Tariq 

## Aim :
         1) To create the spark streaming using Log File generator.
         2) To write a spark word count program of the spark streaming received on a TCP Socket using data server listening.

## Technologies and Tools Used : 
       * Pycharm IDE(i.e., Pyspark)
       * Netcat

## Configurations :

  * I have installed python version 2.7.0.
  * Installed the Spark with the latest version and had set the environmental variables.
  * winutils has been installed and the path has been configured in Environmental variables.
  * Installed the pip and the required packages and set them in Pycharm.
  * Also installed the NetCat and also set the system variables.

## Task-1: To create the spark streaming using Log File generator.

For this i have downloaded the given source code from the spreadsheet and then loaded into the pycharm IDE. Then from 'Project structure' under the settings , i had added the required content roots for this project.'lorem.txt' file that i have used in this program is already present in the given source code.
  For creating "spark streaming using Log File generator", i have used two python files namely 'file.py' and 'streaming.py' (Screenshots attached below for the reference). 
   In 'file.py', i have the code for generating the dynamic log files from 'lorem.txt'. Here i have mentioned the count of the log files to be 30.So the whole text from lorem.txt is divided or split into 30 log text files.The logic that i have used here i have taken the total lines count from 'lorem.txt' then divided the lines into each log file(like series of log files) by giving name to each log text file generated. The writefile() function from the code is used to write into a log file from 'lorem.txt' file.Each new log file will be generated for every five seconds.The below screenshots have the code for 'file.py' file and the logs files generated after running the 'file.py' file.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP4/Documentation/3.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP4/Documentation/8.JPG?raw=true)

The 'streaming.py' file has the code for mapreduce word count. Firstly i have initialized the spark contect and streaming context variables. Also specified the directory name where the generated logs files are present, where after map and reduce key operations are performed on each log.txt files present under log folder and then it will be displayed as the output.
  So i ran this python file soon after running the 'file.py'(i.e., after generating of the log files). for each log file 

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP4/Documentation/4.JPG?raw=true)

Some screenshots of the outputs are shown below:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP4/Documentation/5.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP4/Documentation/6.JPG?raw=true)

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP4/Documentation/7.JPG?raw=true)


### Task-2: To write a spark word count program of the spark streaming received on a TCP Socket using data server listening.

Initially i have installed the netcat which can be used for live streaming of input text. We can know if it is running properly by giving the command 'nc' in the command prompt. For running a code, we need to specify the port number that it should listen to in the command. The command for running is ' ns -l -p 5000 '. Here 5000 is the port number.
  I run this program in PySpark and had given the input for this program in the command prompt by following the command 'ns -l -p 5000' as shown in the below screenshot.

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP4/Documentation/9.JPG?raw=true)

Coming to the code, i had initially set the spark contect and streaming context variables. And the streaming will be performed after every 5 seconds.Data stream will be created and connected to the host with the given port number. Here i have given the port number as 5000. By using the map() function, splitting will be done into key and value pairs. ANd by using 'ReduceByKey()' Function, aggregate that is the word count will be performed. below is the code snippet:

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP4/Documentation/1.JPG?raw=true)

### Output :

The output looks as follows :

![](https://github.com/BinduMadamanchi/Big-Data-Programming/blob/master/Spark/ICP4/Documentation/2.JPG?raw=true)

## Video Link:

There videos part -1 and part-2 can be found from the below link : 

[Video Link for this ICP](https://drive.google.com/open?id=1DvMODVXyKl8ruIWETZVbqFZ_gmmf_rlT)


  





