## **ECLIPSE WITH SCALA**

### **PREREQUISITES**

1)	JDK8

2)	Eclipse for scala IDE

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


**STEP-2:** Download eclipse for scala from below link

http://scala-ide.org/download/sdk.html

**STEP-3:** Install Eclipse

*  Unzip that file and run the application.

<kbd>![eclipse1](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse1.jpg)</kbd>

•	Select the directory as workspace and click on launch

<kbd>![eclipse2](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse2.jpg)</kbd>

•	Create new maven project as follow. Go to the following path "File>>New>>Project>>maven project"

<kbd>![eclipse3](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse3.jpg)</kbd>

•	Click on Next and Then create workspace location or you can use default workspace location.

<kbd>![eclipse4](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse4.jpg)</kbd>

* Click "Next"

<kbd>![eclipse5](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse5.jpg)</kbd>

* Click on “Next”.

•	Type your project name.

<kbd>![eclipse6](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse6.jpg)</kbd>

•	Now your project has been created as follow

<kbd>![eclipse7](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse7.jpg)</kbd>


•	Add scala nature as follow.
Right click on project → configure → Add scala nature.

•	You can build required dependencies in pom.xml by editing it. Or you can add respected jar files by right clicking on project → Build Path → Configure Build Path.

•	After that go to “Libraries > Add external JARs”. Add the jars from the path
  >>\spark-2.0.2-bin-hadoop2.7\jars.

<kbd>![eclipse8](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse8.jpg)</kbd>

•	Now select scala object from “Right click on package → new → scala object and click on finish as follows.

<kbd>![eclipse9](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse9.jpg)</kbd>

•	You have to select scala installation version as well.
Right click on project → scala → set scala installation → select scala version

<kbd>![eclipse10](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse10.jpg)</kbd>

Select “Fixed Scala Installation: 2.11.11(bundled)
•	Now right your code.

          package com.Eclipse_scala

          import org.apache.spark.SparkContext

          import org.apache.spark.SparkConf


          object SparkExample1 {
               def main(args: Array[String]){
               val conf = new SparkConf()
                 .setAppName("Word Count")
                 .setMaster("local")
               val sc = new SparkContext(conf)
    
    
           //loading textFile object
           val textfile = sc.textFile("C://data.txt")
      
          //Read the line and split into words
           val words = textfile.flatMap(line => line.split(" "))
    
          //Assign count(1) to each word
           val counts = words.map(word => (word,1))
    
         //group by key and sum the list of values
           val wordcount = counts.reduceByKey(_+_)
    
         //Sort the result based on key
           val wordcount_sorted = wordcount.sortByKey()
           wordcount_sorted.foreach(println)
          }

       }


•	Output

<kbd>![eclipse 11](https://github.com/N-CP/eclipse-scala/blob/master/eclipse/eclipse11.jpg)</kbd>



















