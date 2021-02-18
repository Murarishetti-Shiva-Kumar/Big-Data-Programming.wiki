# Lesson Plan4: Hive: Hadoop Dependent Query Based NoSQL Database Hive

<b> To perform queries in hive -> give hive in the terminal </b>

![image](https://user-images.githubusercontent.com/60225428/108287626-b270ee80-7150-11eb-8837-f97c67d9eabb.png)

## 1. Use Case based on Petrol or hotel_bookings data.
### Create Hive Tables and Perform Queries for Use Case based on Petrol or hotel_bookings data. For Petrol, see the slides for details or you may try your own queries using hotel_bookings data
create table petrol (distributer_id STRING,distributer_name STRING,amt_IN STRING,amy_OUT STRING,vol_IN INT,vol_OUT INT,year INT) row format delimited fields terminated by ',' stored as textfile;

![image](https://user-images.githubusercontent.com/60225428/108287718-de8c6f80-7150-11eb-8075-c49425ce1a9d.png)

### Load the data into the table
load data local inpath '/home/cloudera/Downloads/petrol.txt' into table petrol;

![image](https://user-images.githubusercontent.com/60225428/108287829-0ed40e00-7151-11eb-83dc-b7e299a88b5d.png)

### Fetch all details from table
select * from petrol;

![image](https://user-images.githubusercontent.com/60225428/108288128-af2a3280-7151-11eb-9daa-517ae5bb3ad6.png)

### Amount of petrol sold by each distributor in an year.
SELECT distributer_name,SUM(vol_OUT)  FROM  petrol GROUP  BY distributer_name;

![image](https://user-images.githubusercontent.com/60225428/108288188-c701b680-7151-11eb-9334-14dd407b9b76.png)

### Top 10 users who sell high amount of petrol
SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT desc limit 10;

![image](https://user-images.githubusercontent.com/60225428/108288270-eb5d9300-7151-11eb-9415-a3acd9134a16.png)

### The people who sell least amount of petrol.
SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT limit 10;

![image](https://user-images.githubusercontent.com/60225428/108288307-fe706300-7151-11eb-893b-4cbcde551f33.png)

### People who sell petrol with a volume difference of more than 500
select distributer_id,year,(vol_IN-vol_OUT) as difference from petrol where (vol_IN-vol_OUT)>500;
### People who sell petrol with a volume difference of more than 400
select distributer_id,year,(vol_IN-vol_OUT) as difference from petrol where (vol_IN-vol_OUT)>400;

![image](https://user-images.githubusercontent.com/60225428/108288379-1d6ef500-7152-11eb-8f46-9df57a3437ca.png)

### The people who sell least amount of petrol using "cluster by".
select distributer_id,vol_OUT from petrol CLUSTER by vol_OUT;

![image](https://user-images.githubusercontent.com/60225428/108288489-48594900-7152-11eb-929b-02ba296d7a01.png)

### The people who sell least amount of petrol using "distribute by".
select distributer_id,vol_OUT from petrol DISTRIBUTE by vol_OUT;

![image](https://user-images.githubusercontent.com/60225428/108288530-5a3aec00-7152-11eb-916a-563f6a17f96b.png)

### The people who sell least amount of petrol using "sort by"
SELECT distributer_id,vol_OUT FROM petrol SORT by vol_OUT;

![image](https://user-images.githubusercontent.com/60225428/108288630-88b8c700-7152-11eb-8917-0b8b2c52610f.png)

## 2. Use Case based on Olympics Data
### Create Hive Tables and Perform Queries for Use Case based on Olympics Data.
create table olympic(athelete STRING,age INT,country STRING,year STRING,closing STRING,sport STRING,gold INT,silver INT,bronze INT,total INT) row format delimited fields terminated by '\t' stored as textfile;

![image](https://user-images.githubusercontent.com/60225428/108288847-f107a880-7152-11eb-8300-5e9d10180427.png)

### Loading the data into the olympics table
load data local inpath '/home/cloudera/Downloads/olympic_data.csv' into table olympic;

![image](https://user-images.githubusercontent.com/60225428/108288901-08469600-7153-11eb-8f50-ef7c521f64cb.png)

### Medals got by all the countries in swimming.
select country,SUM(total) from olympic where sport = "Swimming" GROUP BY country;

![image](https://user-images.githubusercontent.com/60225428/108288950-1d232980-7153-11eb-81c3-749415796475.png)

### Year wise medals won by India.
select year,SUM(total) from olympic where country = "India" GROUP BY year;

![image](https://user-images.githubusercontent.com/60225428/108288986-32985380-7153-11eb-9fde-abb984da84e7.png)

### Medals won by each country.
select country,SUM(total) from olympic GROUP BY country;

![image](https://user-images.githubusercontent.com/60225428/108289029-493eaa80-7153-11eb-8004-ea5d51a21d2e.png)

### Total gold medals won by each country.
select country,SUM(gold) from olympic GROUP BY country;

![image](https://user-images.githubusercontent.com/60225428/108289106-65dae280-7153-11eb-924e-af05897c460b.png)

### Medals won every year in shooting.
select * from olympic where sport='Shooting' order by year;

![image](https://user-images.githubusercontent.com/60225428/108289140-7db26680-7153-11eb-81f1-5de751e1cee1.png)

## 3. Use Case based on Movielens dataset which has 3 datasets as movies, users and ratings
### Create 3 tables called movies, ratings and users. Load the data into tables.
### Create table movies.
create table movies(id int, title string,genre string)  row format delimited  fields terminated by ','  stored as textfile;

![image](https://user-images.githubusercontent.com/60225428/108289351-e863a200-7153-11eb-9ee6-1fbd445a0eb7.png)

### loading into movies tables
load data local inpath '/home/cloudera/Downloads/movies.csv' into table movies;

![image](https://user-images.githubusercontent.com/60225428/108289424-fc0f0880-7153-11eb-8781-045ef01c447f.png)

### Create table ratings.
create table ratings(userid int,id int,rating int,timestamp string) row format delimited fields terminated by ',' stored as textfile;

![image](https://user-images.githubusercontent.com/60225428/108289467-147f2300-7154-11eb-8a6f-d3cdce29ebc9.png)

### loading into ratings table
load data local inpath '/home/cloudera/Downloads/ratings.csv' into table ratings;

![image](https://user-images.githubusercontent.com/60225428/108289528-2f519780-7154-11eb-9135-6769c17c77b5.png)

### Create table users
create table users(userid int,gender string,id int,ratingsgiven int,zip string) row format delimited fields terminated by ',' stored as textfile;

![image](https://user-images.githubusercontent.com/60225428/108289616-54460a80-7154-11eb-860a-e64c8e2409cb.png)

### loading into users table
load data local inpath '/home/cloudera/Downloads/users.txt' into table users;

![image](https://user-images.githubusercontent.com/60225428/108289659-69229e00-7154-11eb-8fd3-788b9821f82c.png)

### List all movies with genre of movie is “Action” and “Drama”
select * from movies where genre like '%Drama%' and genre like '%Action%';

![image](https://user-images.githubusercontent.com/60225428/108289691-7e97c800-7154-11eb-9693-ed537e10d09a.png)

### List movie ids of all movies with rating equal to 5.
select M.id, MR.rating from movies M join ratings MR on (M.id=MR.id) where MR.rating = 5.0;

![image](https://user-images.githubusercontent.com/60225428/108289732-94a58880-7154-11eb-8243-c63fd80f3a2a.png)
![image](https://user-images.githubusercontent.com/60225428/108289748-9ff8b400-7154-11eb-8dc2-de182c87b4e0.png)

### Find top 11 average rated "Action" movies with descending order of rating.
select M.title,avg(MR.rating) as a from movies M join ratings MR on (M.id=MR.id) where M.genre like '%Action%' group by M.title order by a desc limit 11;

![image](https://user-images.githubusercontent.com/60225428/108289817-c0287300-7154-11eb-9228-6abcc6f92b10.png)
![image](https://user-images.githubusercontent.com/60225428/108289857-d2a2ac80-7154-11eb-8dc8-9d76e35045fc.png)

All the commands can be found in: https://github.com/Murarishetti-Shiva-Kumar/Big-Data-Programming/blob/main/ICP%204/Queries.sql