### **PYCHARM-PYSPARK CONFIGURATION**


### **Prerequisites:** 
1.	JDK8
2.	Python(2.7.14)
3.	PyCharm Community Edition
4.	Spark


**STEP-1:** Download java from below link

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

•	Follow the step to install java.

1)	Double click on downloaded java file for installation. It will show following window.Click on “next”.

<kbd>![java1](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala1.jpg)</kbd>

2)	After that it will show following window.

<kbd>![java2](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala2.jpg)</kbd>

3)	Again click on “next”. It will ask for destination folder for java installation.

<kbd>![java3](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala3.jpg)</kbd>


4)	Hit “next”. Your installation of java is done

<kbd>![java4](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala4.jpg)</kbd>

Click on “Close”.

•	Now set the environment variable for java. Follow the below steps.

1)	Go to the “control panel” in your pc and select “Advance System Settings”. It will show following window.

<kbd>![java5](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala5.jpg)</kbd>

2)	Click on “Environment Variables…”.It will show following window.

<kbd>![java6](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala6.jpg)</kbd>

3)	Click on “New…” under  “User variables” and set “JAVA_HOME” as follow. Add the path for your java in JAVA_HOME. 

<kbd>![java7](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala7.jpg)</kbd>

Click on “OK”. Your java home will set.

4)	After that click on “Path” in System variables and click on “Edit..”.

<kbd>![java8](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala8.jpg)</kbd>

5)	It will Show following window

<kbd>![java9](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala9.jpg)</kbd>

6)	Click on New and add the following path of java.

C:\Program Files\Java\jdk1.8.0_151\bin

Click on “OK”.

7)	 After that save the changes by clicking “Ok” as following window.

<kbd>![java10](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala10.jpg)</kbd>

8)	Again click “OK” in following window and save the changes.

<kbd>![java11](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/java1.jpg)</kbd>

9)	Restart your machine and Check whether your java is installed or not.

10)	Go to Command prompt and hit “java -version”. It will give following Output.

<kbd>![java12](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/scala11.jpg)</kbd>


**STEP-2**: Download Pycharm-CE from following link.

https://www.jetbrains.com/pycharm/download/#section=windows

* Download Community Edition as given bellow image

<kbd>![pycharm](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm1.jpg)</kbd>

* Install Pycharm 

1)	Double click on downloaded file of pycharm. It will show following window

<kbd>![pycharm2](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm2.jpg)</kbd>

2)	Hit “Next” It will give following window

<kbd>![pycharm3](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm3.jpg)</kbd>

3)	Hit “Next”. It will give following window. Select the options as given below.

<kbd>![pycharm4](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm4.jpg)</kbd>

4)	Hit “Next”. It will Show following window.

<kbd>![pycharm5](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm5.jpg)</kbd>

5)	Click on “Install”. After installation click on “Finish” as given in following window.

<kbd>![pycharm6](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm6.jpg)</kbd>

6)	Pycharm is installed. Run pycharm. It will ask to agree terms and conditions.

<kbd>![pycharm7](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm7.png)</kbd>


7)	Click on “Accept”. It will show following window.

<kbd>![pycharm8](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm8.jpg)</kbd>

8)	You can skip this step. Click on skip. It will give following result

<kbd>![pycharm9](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm9.jpg)</kbd>

9)	Select “Open” or “Create New Project”. UI for Pycharm will Occur as follow

<kbd>![pycharm10](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/pycharm10.jpg)</kbd>

**STEP-3**: Download &Install Python from following link.

https://www.python.org/downloads/release/python-2714/

* Download 64-bit python file(MSI installer)

1)	Double Click on downloaded file. Follow the below steps

<kbd>![python1](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/python1.jpg)</kbd>

2)	Click on “Next”. 

<kbd>![python2](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/python2.jpg)</kbd>

3)	Click on “Next”.

<kbd>![python3](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/python3.jpg)</kbd>

4)	Click on “Next”.

Click on “Finish”.

5)	Set the python home in environment variable as follow.

Go to the =>   control panel >Advance System Settings > Environment variables. And add the path for python as follow.

6)	Click on “New” in User variables and add path as below and click “OK”.

<kbd>![python5](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/python5.jpg)</kbd>

7)	Again click on “Path” under System Variables and click on “Edit” and add the path of python as follow and click “OK”.

<kbd>![python7](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/python6.jpg)</kbd>

8)	Restart PC and Check your python is installed or not using command prompt as follow

<kbd>![python8](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/python7.jpg)</kbd>


9) You can install python by downloading anaconda. It will install all the packages as well as some python editor related to python. Following is the link to download the anaconda.

https://www.anaconda.com/download/

**STEP-4**: Download & Install Spark from following link

https://spark.apache.org/downloads.html

1)	Download latest version of spark and Extract the downloaded zip file. Give the path of spark in Environmental variable as follow.

Go to the =>   control panel >Advance System Settings > Environment variables. And add the path for Spark as follow.

2)	Click on “New” in User variables and add path as below and click “OK”.

<kbd>![spark1](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark1.jpg)</kbd>
 
3)	Again click on “Path” under System Variables and click on “Edit” and add the path of Spark as follow and click “OK”.

<kbd>![spark2](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark2.jpg)</kbd>
 
**STEP-5**: Download Hadoop for providing winutils for spark from following link

https://github.com/steveloughran/winutils

1)	Download zip file and extract it. Move the relevant hadoop folder in another folder and give the path of hadoop in environment variables to set hadoop home as follow

<kbd>![spark3](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark3.jpg)</kbd>
 
2)	Again click on “Path” under System Variables and click on “Edit” and add the path of Hadoop as follow and click “OK”.

<kbd>![spark4](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark4.jpg)</kbd>
 
3)	Check your spark is correctly installed or not by using following command in command prompt

>>spark-shell                

* It will give following result

<kbd>![spark5](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark5.jpg)</kbd>
 

**STEP-6:** Install Pyspark as follow.
  
<kbd>![spark6](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark6.jpg)</kbd>

1)	Check whether your pyspark is working or not as follow
 
<kbd>![spark7](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark7.jpg)</kbd>

**STEP-7**: Create project in Pycharm


1)	Open the pycharm community edition

Click on “File>New project” It will give following window

<kbd>![spark8](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark8.jpg)</kbd>
 
2)	Give your project name and select the python interpreter as above.


3)	Then click on your “Project>New>Python file” It will give the following window
  
<kbd>![spark9](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark9.jpg)</kbd>

Give the file name and hit “OK”. It will create a python file where you can write your code.


4)	Following is the sample pyspark code in pycharm

<kbd>![spark10](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/spark10.jpg)</kbd>

**Code –**

     import os
     import sys

     # Path for spark source folder
     os.environ['SPARK_HOME']="C:\Users\Big-Data\pyspark\spark-2.2.0-bin-hadoop2.7"

     # Append pyspark  to Python Path
     sys.path.append(" C:\Users\Big-Data\pyspark\spark-2.2.0-bin-hadoop2.7\python ")

     from pyspark import SparkContext
     from pyspark import SparkConf

     print ("Successfully imported Spark Modules")


     conf = SparkConf().setAppName('pyspark').setMaster('local')
     sc = SparkContext(conf=conf)
     array = [1,2,3,4]
     words = sc.parallelize(array)
     print words.count()




