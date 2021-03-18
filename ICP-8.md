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

![image](https://user-images.githubusercontent.com/60225428/111677676-6ff10f00-87ed-11eb-9a49-830d7439423c.png)

4.Now put the dependencies inside the build.sbt folder

scalaVersion := "2.11.8"

libraryDependencies ++= Seq(
  "org.apache.spark" %% "spark-core" % "2.1.0",
  "org.apache.spark" %% "spark-sql" % "2.1.0"
)

![image](https://user-images.githubusercontent.com/60225428/111677792-8f883780-87ed-11eb-8f1a-7426dacac872.png)

5.Now create a new package inside the scala folder and create a scala object inside the package

![image](https://user-images.githubusercontent.com/60225428/111678057-dbd37780-87ed-11eb-973c-04ed74df132f.png)

![image](https://user-images.githubusercontent.com/60225428/111678138-f6a5ec00-87ed-11eb-81f2-a8c9f4474d51.png)

![image](https://user-images.githubusercontent.com/60225428/111677906-b2b2e700-87ed-11eb-97f9-465b23ea31a9.png)

Project folder structure looks like this:

![image](https://user-images.githubusercontent.com/60225428/111678279-1c32f580-87ee-11eb-9d69-75f2327ca900.png)

6.Now create a run configuration with main class as packagename.objectname and set the arguments as input output and select the default jdk

## 1. Spark Programming: for word count
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.

Create an input file with some data inside the input folder to calculate the wordcount of that input file

![image](https://user-images.githubusercontent.com/60225428/111678571-716f0700-87ee-11eb-8c96-741f1de6fabe.png)

Source folder of ICP 8 contains the file called "WordCount.scala" which has the code for word count as shown in below.

This code also consists of two transformations namely count() and top().

![image](https://user-images.githubusercontent.com/60225428/111682411-4edeed00-87f2-11eb-8fad-1a55c3bedd4e.png)

spark wordcount takes place in three phases like the map, flat map, reduce

![image](https://user-images.githubusercontent.com/60225428/111678667-8c417b80-87ee-11eb-90bd-0446f6efebec.png)

The input which we are giving will be splitted into lines and later in to words with the help of flat map and each word is mapped with a 1 with the help of the map function which later undergoes reduction to key value pairs of wordcount.

![image](https://user-images.githubusercontent.com/60225428/111681873-bea0a800-87f1-11eb-9b82-34abdc005d3a.png)

output after reduce phase

![image](https://user-images.githubusercontent.com/60225428/111682112-fe678f80-87f1-11eb-91db-2cc6796365c6.png)

![image](https://user-images.githubusercontent.com/60225428/111682163-09222480-87f2-11eb-9e14-24c7c9d3f108.png)

<b> Two Spark Transformations and Actions </b>

1.The spark transformations involved here are map and flatmap.

2.And the actions are count() , map() and take()

3.The count() function is used to calculate the number of words in the input .Here the input contains all the values in the words.

## Secondary Sorting in Map Reduce
Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.

Create an input file with some data inside it

