# Lesson Plan5: Hadoop and SQL Transfer Tool - Sqoop

<b> To use mysql in cloudera </b>

"sudo service mysqld start" command starts the sql service.

![image](https://user-images.githubusercontent.com/60225428/109098253-94723380-76e6-11eb-9b2f-19a081601cff.png)

To go inside the cloudera mysql "mysql -uroot -pcloudera". Here, user is root, password is cloudera

![image](https://user-images.githubusercontent.com/60225428/109098446-f59a0700-76e6-11eb-9616-25b2cf6de649.png)

To get list of available databases

![image](https://user-images.githubusercontent.com/60225428/109098522-20845b00-76e7-11eb-919f-58712bfffc87.png)

Creating Database in mysql

![image](https://user-images.githubusercontent.com/60225428/109098654-4d387280-76e7-11eb-9a28-e371932fb606.png)

Using the created database

![image](https://user-images.githubusercontent.com/60225428/109098718-67725080-76e7-11eb-8db6-f31aa7c44b59.png)

## 1. Use Sqoop to import and export mySQL Tables to HDFS.
##  1a. Importing Data from mysql to hadoop
Creating table and inserting data into it

![image](https://user-images.githubusercontent.com/60225428/109098832-a30d1a80-76e7-11eb-86e1-fd2382feee4f.png)

![image](https://user-images.githubusercontent.com/60225428/109099178-45c59900-76e8-11eb-9f3b-f86aa0b15db7.png)

Viewing the data in the table

![image](https://user-images.githubusercontent.com/60225428/109100114-e7011f00-76e9-11eb-80f4-2d9979858810.png)

Now, let's import data from mysql to hadoop using sqoop

sqoop import --connect jdbc:mysql://localhost/icp5db --username root --password cloudra --table acad --m 1;

Here we have set the number of mappers to 1. If we did not set the mapper value by default value of the mappers accessing RDBMS will be 4.

![image](https://user-images.githubusercontent.com/60225428/109100325-465f2f00-76ea-11eb-9ddc-861562135904.png)

![image](https://user-images.githubusercontent.com/60225428/109100427-74447380-76ea-11eb-80dd-ad2b84e5407d.png)

We shall view the data in hue browser

![image](https://user-images.githubusercontent.com/60225428/109100460-8cb48e00-76ea-11eb-8cef-fd4e825eb801.png)

To view in the terminal

![image](https://user-images.githubusercontent.com/60225428/109100767-1f552d00-76eb-11eb-933b-259c84d617eb.png)

## 1b. Exporting data from hadoop to mysql

We shall create a table in mysql to export data into it

![image](https://user-images.githubusercontent.com/60225428/109101035-95f22a80-76eb-11eb-9475-ed4ecb97e1b9.png)

Exporting data from hadoop to mysql using sqoop command "sqoop export --connect jdbc:mysql://localhost/icp5db --username root --password cloudera --table acad_export --export-dir /user/cloudera/acad/part-m-00000;"

![image](https://user-images.githubusercontent.com/60225428/109101541-83c4bc00-76ec-11eb-92c1-6445109187d6.png)

![image](https://user-images.githubusercontent.com/60225428/109101565-8fb07e00-76ec-11eb-8af9-9fd9cc6fc3bf.png)

We shall check data in mysql

select * from acad_export;

![image](https://user-images.githubusercontent.com/60225428/109101625-b1aa0080-76ec-11eb-9d27-b653c36318ed.png)

## 2. Create Hive Tables through HQL Script, Use Sqoop to import and export tables to Relational Databases

## 2a. Consider the dataset which has the complex data types such as array, Map, Structs

![image](https://user-images.githubusercontent.com/60225428/109102071-aa372700-76ed-11eb-90a5-57511049421d.png)

![image](https://user-images.githubusercontent.com/60225428/109102088-b28f6200-76ed-11eb-8b50-8232d4e1678f.png)

LOAD DATA LOCAL INPATH '/home/cloudera/Downloads/employees.txt' INTO TABLE employees;

![image](https://user-images.githubusercontent.com/60225428/109102110-bde28d80-76ed-11eb-97de-845a1e8a859f.png)

Viewing the loaded data in hive

![image](https://user-images.githubusercontent.com/60225428/109102287-203b8e00-76ee-11eb-81d6-4a3247369516.png)

Quering in hive

![image](https://user-images.githubusercontent.com/60225428/109102329-36e1e500-76ee-11eb-9c42-3c81b8c28a0e.png)

To get information of the table "DESCRIBE EXTENDED employees;"

![image](https://user-images.githubusercontent.com/60225428/109102396-698bdd80-76ee-11eb-9772-4e3780d2ebb5.png)

Dropping table in hive

![image](https://user-images.githubusercontent.com/60225428/109102430-7c061700-76ee-11eb-8516-2c1d4c0b5f78.png)

Exporting complex data like array can be done by using "varchar" type.

![image](https://user-images.githubusercontent.com/60225428/109102571-cab3b100-76ee-11eb-89a8-f0cce1af2a9f.png)

Creating table in mysql with required structure

![image](https://user-images.githubusercontent.com/60225428/109103648-e324cb00-76f0-11eb-8060-c3a5843402ce.png)

exporting complex data from hadoop to mysql

![image](https://user-images.githubusercontent.com/60225428/109102693-05b5e480-76ef-11eb-86c8-55f09703b5a5.png)

## 2b. Exporting data from hadoop to mysql

Creating the table in hive

![image](https://user-images.githubusercontent.com/60225428/109102784-36961980-76ef-11eb-9137-cd5bc83956b2.png)

loading data into hive using the data set file

![image](https://user-images.githubusercontent.com/60225428/109103011-a3a9af00-76ef-11eb-8584-dac9fe0b570c.png)

Creating table in mysql

![image](https://user-images.githubusercontent.com/60225428/109103054-bf14ba00-76ef-11eb-993e-df90b3e8908e.png)

Exporting data from hadoop to mysql

sqoop export --connect jdbc:mysql://localhost/icp5db --username root --password cloudera --table empNew --export-dir /user/hive/warehouse/emp -m 1;

![image](https://user-images.githubusercontent.com/60225428/109103222-161a8f00-76f0-11eb-82d0-570e3c3944c6.png)

![image](https://user-images.githubusercontent.com/60225428/109103239-216dba80-76f0-11eb-9a86-540e26d4b32e.png)

Verifying data in mysql

![image](https://user-images.githubusercontent.com/60225428/109103287-38aca800-76f0-11eb-8437-f3a01636865f.png)

Now, we shall import data from mysql to hadoop

sqoop import --connect jdbc:mysql://localhost/icp5db --username root --password cloudera --table empNew --hive-import --create-hive-table --hive-table deafult.empNew2 -m 1;

![image](https://user-images.githubusercontent.com/60225428/109103331-4d893b80-76f0-11eb-9f65-7af21e76c6e0.png)

![image](https://user-images.githubusercontent.com/60225428/109103509-9ccf6c00-76f0-11eb-97b7-13920d28605c.png)

Validating data in mysql and hadoop

![image](https://user-images.githubusercontent.com/60225428/109103549-b5d81d00-76f0-11eb-9353-93df7d0e2787.png)

![image](https://user-images.githubusercontent.com/60225428/109103596-cb4d4700-76f0-11eb-903e-0b24c6ee1f4b.png)

## 3. Perform three queries from datasets
## 3a. Create SQL Table and import as Hive
Creating a table in mysql.

![image](https://user-images.githubusercontent.com/60225428/109104343-6d6d2f00-76f1-11eb-9b9e-00c9904a8534.png)

loading the dataset into table "load data local inpath '/home/cloudera/Downloads/dividends.csv' into table dividends;"

![image](https://user-images.githubusercontent.com/60225428/109104483-a86f6280-76f1-11eb-94df-accd0e47b6b7.png)

validating data in hue browser

![image](https://user-images.githubusercontent.com/60225428/109104514-b9b86f00-76f1-11eb-886c-83bbd67c859b.png)

Querying data in hive

select * from dividends sort by date-cal limit 2;

![image](https://user-images.githubusercontent.com/60225428/109104771-3b100180-76f2-11eb-882e-1d937d819ec9.png)
![image](https://user-images.githubusercontent.com/60225428/109104796-4b27e100-76f2-11eb-9f55-35a7dec5051c.png)

Now let's create table in mysql

![image](https://user-images.githubusercontent.com/60225428/109104866-6d216380-76f2-11eb-8450-cdca55cffcab.png)

Exporting data from hadoop to mysql using sqoop command "sqoop export --connect jdbc:mysql://localhost/icp5db --username root --password cloudera --table dividends --export-dir /user/hive/warehouse/dividends/dividends.csv -m 1;"

![image](https://user-images.githubusercontent.com/60225428/109104973-a3f77980-76f2-11eb-935d-5704e50174cb.png)

![image](https://user-images.githubusercontent.com/60225428/109105001-ae197800-76f2-11eb-9956-c68358c8b2a7.png)

Validating data in mysql after exporting from hadoop to mysql

![image](https://user-images.githubusercontent.com/60225428/109105059-cbe6dd00-76f2-11eb-9616-12f343d98f4c.png)

## 3b. Calculate Statistics, WordCount, Identify a pattern from data.

Calculating the wordcount, here data consists of the date and dividend values. so i have calculated the count of the years available in the data using mysql & hive

select year(date_cal), count(year(date_cal)) as "count" from dividends group by year(date_cal);

![image](https://user-images.githubusercontent.com/60225428/109105518-b4f4ba80-76f3-11eb-9bdc-1fc2726ab0ca.png)

select year(date_cal), count(year(date_cal)) from dividends group by year(date_cal);

![image](https://user-images.githubusercontent.com/60225428/109105541-c342d680-76f3-11eb-9ff5-9c36a08807b9.png)

Calculating the statistics using compute statistics "analyze table dividends compute statistics;"

![image](https://user-images.githubusercontent.com/60225428/109105633-f4230b80-76f3-11eb-9d54-b2cf929a49de.png)

To identify patterns in the data, i have calculated which dates has the dividend values as '0.55'

select date_cal from dividends where value like '%0.55%';

![image](https://user-images.githubusercontent.com/60225428/109105657-ff763700-76f3-11eb-9540-495a1d05dfc1.png)

All the commands can be found in: https://github.com/Murarishetti-Shiva-Kumar/Big-Data-Programming/blob/main/ICP%205/Queries.sql