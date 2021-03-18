# Lesson Plan8: Apache Spark

<b> Steps for installation of spark and scala </b>

1.Install spark with suitable version of Hadoop

2.Set path for spark home in the user & system environmental variables

![image](https://user-images.githubusercontent.com/60225428/111571255-70998f00-8774-11eb-9568-6d6b0e56cec5.png)

3.Add the bin folder of Spark Home to existing path variables in both user & system environmental variables

![image](https://user-images.githubusercontent.com/60225428/111571380-ae96b300-8774-11eb-821a-c5b1ce6c2821.png)

4.Now download the winutils of specific hadoop version and place it inside the bin of the spark

5.Now type spark-shell and check the scala version

![image](https://user-images.githubusercontent.com/60225428/111571169-4ba51c00-8774-11eb-8486-5a2bfc7905f4.png)

6.Now install intellij and add scala plugin to the software

<b> Creation of project in Intellij </b>

1.Create a new project in intellij and select scala and sbt

![image](https://user-images.githubusercontent.com/60225428/111571724-3bda0780-8775-11eb-9528-228b76c1d947.png)

2.Now click next and give the project name

3.Now create the scala project as below

4.Now put the dependencies inside the build.sbt folder

libraryDependencies ++= Seq(

"org.apache.spark" %% "spark-core" % "2.1.0",

"org.apache.spark" %% "spark-sql" % "2.1.0" )

5.Now create a new package inside the scala folder and create a scala object called wordcount

6.Now create a run configuration with main class as packagename.objectname and set the arguments as input output and select the default jdk

## 1. Spark Programming: for word count
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.