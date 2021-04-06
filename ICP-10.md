## Lesson Plan10: Data Frame and SQL

Spark is written in the Scala programming language and requires the Java Virtual Machine (JVM) to run. Therefore, our first task is to download Java.

!apt-get install openjdk-8-jdk-headless -qq > /dev/null

![image](https://user-images.githubusercontent.com/60225428/113643791-c0b79300-9648-11eb-85d8-e4c739f3c772.png)

Next, we will install Apache Spark 3.1.1 with Hadoop 2.7

!wget -q https://www-us.apache.org/dist/spark/spark-3.1.1/spark-3.1.1-bin-hadoop2.7.tgz

![image](https://user-images.githubusercontent.com/60225428/113643840-df1d8e80-9648-11eb-8554-271dedfe53c7.png)

Now, we just need to unzip that folder.

!tar xf spark-3.1.1-bin-hadoop2.7.tgz

![image](https://user-images.githubusercontent.com/60225428/113643873-f8263f80-9648-11eb-882e-a886b3a85543.png)

There is one last thing that we need to install and that is the findspark library. It will locate Spark on the system and import it as a regular library.

!pip install -q findspark

![image](https://user-images.githubusercontent.com/60225428/113643907-0bd1a600-9649-11eb-8559-b7478f4f2873.png)

Now that we have installed all the necessary dependencies in Colab, it is time to set the environment path. This will enable us to run Pyspark in the Colab environment.

import os

os.environ["JAVA_HOME"] = "/usr/lib/jvm/java-8-openjdk-amd64"

os.environ["SPARK_HOME"] = "/content/spark-3.1.1-bin-hadoop2.7"

![image](https://user-images.githubusercontent.com/60225428/113643954-29067480-9649-11eb-9229-6d8112791b66.png)

We need to locate Spark in the system. For that, we import findspark and use the findspark.init() method.

import findspark

findspark.init()

![image](https://user-images.githubusercontent.com/60225428/113643989-420f2580-9649-11eb-8215-fea93f35bebf.png)

If you want to know the location where Spark is installed, use findspark.find()

![image](https://user-images.githubusercontent.com/60225428/113644143-ae8a2480-9649-11eb-87cf-4d4e16d4e292.png)

Now, we can import SparkSession from pyspark.sql and create a SparkSession, which is the entry point to Spark.

You can give a name to the session using appName() and add some configurations with config() if you wish.

from pyspark.sql import SparkSession

spark = SparkSession.builder\
        .master("local")\
        .appName("BDP ICP10")\
        .config('spark.ui.port', '4050')\
        .getOrCreate()

![image](https://user-images.githubusercontent.com/60225428/113645918-653bd400-964d-11eb-8e04-aa962ef7cb87.png)

print the SparkSession variable.

spark

![image](https://user-images.githubusercontent.com/60225428/113644288-0e80cb00-964a-11eb-9371-d3340695787a.png)

If you want to view the Spark UI, you would have to include a few more lines of code to create a public URL for the UI page.

!wget https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-amd64.zip

!unzip ngrok-stable-linux-amd64.zip

get_ipython().system_raw('./ngrok http 4050 &')

!curl -s http://localhost:4040/api/tunnels

![image](https://user-images.githubusercontent.com/60225428/113644987-9fa47180-964b-11eb-8cb6-02d18ffab986.png)

![image](https://user-images.githubusercontent.com/60225428/113644913-6d930f80-964b-11eb-9662-f0aa56b01e5b.png)

### Part – 1

<b> 1. Import the dataset and create data frames directly on import. </b>

![image](https://user-images.githubusercontent.com/60225428/113645825-40476100-964d-11eb-9e13-35d50f463a59.png)

![image](https://user-images.githubusercontent.com/60225428/113646009-8dc3ce00-964d-11eb-8352-df8af4050ad6.png)

<b> 2. Save data to file. </b>

![image](https://user-images.githubusercontent.com/60225428/113646132-cebbe280-964d-11eb-8281-e028771c21f6.png)

![image](https://user-images.githubusercontent.com/60225428/113646251-0cb90680-964e-11eb-9724-93bbe283f816.png)

![image](https://user-images.githubusercontent.com/60225428/113646295-2b1f0200-964e-11eb-9d89-492e801c30a5.png)

<b> 3. Check for Duplicate records in the dataset. </b>

![image](https://user-images.githubusercontent.com/60225428/113646365-4ee24800-964e-11eb-9eda-25e1ee452c8c.png)

Checking whether any duplicates are present.

![image](https://user-images.githubusercontent.com/60225428/113646447-73d6bb00-964e-11eb-8431-9b917c675763.png)

<b> 4. Apply Union operation on the dataset and order the output by Country Name alphabetically. </b>

Creating two tables based on gender(Male, Female) and merging them using union operation

![image](https://user-images.githubusercontent.com/60225428/113646710-f9f30180-964e-11eb-89f1-96461a671cd0.png)

<b> 5. Use Groupby Query based on treatment. </b>

![image](https://user-images.githubusercontent.com/60225428/113646802-2b6bcd00-964f-11eb-9fc8-843e05510f2e.png)

### Part – 2

<b> 1. Apply the basic queries related to Joins and aggregate functions (at least 2) </b>

Join Function

1. Selecting the people from male and female tables joined by country

![image](https://user-images.githubusercontent.com/60225428/113647546-a5508600-9650-11eb-8246-3ddbdda5e02f.png)

2. Selecting the people from male and female tables joined by State

![image](https://user-images.githubusercontent.com/60225428/113647580-b600fc00-9650-11eb-9988-2324b655ad71.png)

Aggregate Function

Calculating sum of age of all the people

![image](https://user-images.githubusercontent.com/60225428/113647758-0415ff80-9651-11eb-9aab-13669b60c067.png)

<b> 2. Write a query to fetch 13th Row in the dataset. </b>

Identifying the 13th row of the dataframe using limit 13 then displaying it

![image](https://user-images.githubusercontent.com/60225428/113647836-2dcf2680-9651-11eb-9e99-6c2809434ca1.png)

13th row in the csv file.

![image](https://user-images.githubusercontent.com/60225428/113647933-60791f00-9651-11eb-9ca3-46a74b4a575b.png)

<b> Mounting the drive to push the generated csv files to drive </b>

![image](https://user-images.githubusercontent.com/60225428/113648647-8ce16b00-9652-11eb-9489-2016ed0a8467.png)