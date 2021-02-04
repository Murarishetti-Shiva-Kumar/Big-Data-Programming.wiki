# Lesson 2: Hadoop MapReduce and Hadoop Distributed File System (HDFS)

## Use case Description:
![image](https://user-images.githubusercontent.com/60225428/106800793-8a4ca000-6626-11eb-837b-295a9f281a60.png)

## 1. Counting the frequency of words in the given input([WordCount.txt](https://github.com/Murarishetti-Shiva-Kumar/Big-Data-Programming/files/5921085/WordCount.txt)) with MapReduce algorithm
We shall create project in Eclipse and import the required External JAR files.

![image](https://user-images.githubusercontent.com/60225428/106804379-f0d3bd00-662a-11eb-9300-ffdca82e04db.png)

![image](https://user-images.githubusercontent.com/60225428/106803827-380d7e00-662a-11eb-9647-a5414b596d16.png)

![image](https://user-images.githubusercontent.com/60225428/106803252-9f76fe00-6629-11eb-981d-62211cb3bc73.png)

![image](https://user-images.githubusercontent.com/60225428/106804594-3abca300-662b-11eb-86f9-c3984381966d.png)

Creating Class File and exporting it as JAR file

![image](https://user-images.githubusercontent.com/60225428/106804250-c97cf000-662a-11eb-8ade-5d8ad3cfb2ad.png)

![image](https://user-images.githubusercontent.com/60225428/106804797-78213080-662b-11eb-8a57-159288dc3d42.png)

![image](https://user-images.githubusercontent.com/60225428/106805540-6f7d2a00-662c-11eb-918e-9f91fb843983.png)

![image](https://user-images.githubusercontent.com/60225428/106805658-99365100-662c-11eb-9580-6fe547427de0.png)

![image](https://user-images.githubusercontent.com/60225428/106805762-b2d79880-662c-11eb-85f7-c9fc17275926.png)

![image](https://user-images.githubusercontent.com/60225428/106805888-df8bb000-662c-11eb-857d-8695119af818.png)

Creating directory in HDFS for input files

![image](https://user-images.githubusercontent.com/60225428/106805946-f3371680-662c-11eb-9d0e-6494723fc862.png)

Copying the WordCount file from local to HDFS

![image](https://user-images.githubusercontent.com/60225428/106806213-47da9180-662d-11eb-8f4d-fa6cf59f1c2c.png)

![image](https://user-images.githubusercontent.com/60225428/106806435-9720c200-662d-11eb-9d2e-0bc48f289f87.png)

Executing the generated JAR file. i.e: Executing the MapReduce code

![image](https://user-images.githubusercontent.com/60225428/106833337-f7792900-6658-11eb-9b74-0ba99872ab3b.png)

![image](https://user-images.githubusercontent.com/60225428/106806522-b0c20980-662d-11eb-90fd-b022e08e743d.png)

It generates two files in the output folder, one is _SUCCESS and the other is part-r-00000. The output can be found in part-r-00000.

![image](https://user-images.githubusercontent.com/60225428/106806811-08607500-662e-11eb-9b12-6c7e5e7466eb.png)

In Mapper we are Splitting the words into tokens, Mapping the tokens generated, then shuffling the tokens based on the first character

![image](https://user-images.githubusercontent.com/60225428/106807745-1fec2d80-662f-11eb-9528-971a98397058.png)

In Reducer, we are aggregating the shuffled tokens and generating the word count.

![image](https://user-images.githubusercontent.com/60225428/106808412-f7186800-662f-11eb-88cd-e0d3bce83017.png)

## 2. Counting the frequency of words in given text file that starts with letter ‘a’

Creating the class file, exporting it as JAR file.

![image](https://user-images.githubusercontent.com/60225428/106815297-3eefbd00-6639-11eb-8e66-d33911f4bdb3.png)

Executing the generated JAR file

![image](https://user-images.githubusercontent.com/60225428/106815631-c1787c80-6639-11eb-990d-f32bbf157cc7.png)

It generates two files in the output folder, one is _SUCCESS and the other is part-r-00000. The output can be found in part-r-00000.

![image](https://user-images.githubusercontent.com/60225428/106815423-71011f00-6639-11eb-80b0-3145563feff9.png)

In Mapper we are Splitting the words into tokens, Mapping the tokens generated, filtering the tokens starting with 'a'.

<b> To increase efficiency we are filtering the tokens starting with 'a' in Mapper rather than reducer. This is because instead of dual loading i.e: Mapper complete data into local disk then reducer filtering, we are filtering at Mapper phase and output is stored into local disk, reducer executes the output of the Mapper from the local disk. <b>

![image](https://user-images.githubusercontent.com/60225428/106815893-27fd9a80-663a-11eb-8e9f-33aa7d878151.png)

In Reducer, we are aggregating the tokens and generates the word count.

![image](https://user-images.githubusercontent.com/60225428/106816044-685d1880-663a-11eb-8b37-a15598798d58.png)

## Bonus Question:
## Determine the prime number in input and print number only once

Creating the class file, exporting it as JAR file. Executing the generated JAR file

![image](https://user-images.githubusercontent.com/60225428/106819142-0226c480-663f-11eb-8837-40fb679df0ed.png)

It generates two files in the output folder, one is _SUCCESS and the other is part-r-00000. The output can be found in part-r-00000.

![image](https://user-images.githubusercontent.com/60225428/106819443-6cd80000-663f-11eb-8641-01b7c0cc9303.png)

In Mapper, we are splitting the given input and generating tokens. If there is any repeated values the combiner passes the unique value of the keys to the reducer.

![image](https://user-images.githubusercontent.com/60225428/106822262-6f892400-6644-11eb-8e53-d1a12ac61c6d.png)

In Reducer, First we are converting the input to integer and performing the logic of prime number. If it is prime number displaying the output as 0 otherwise 1.

![image](https://user-images.githubusercontent.com/60225428/106822451-cabb1680-6644-11eb-9290-132d8b2e02e7.png)

![image](https://user-images.githubusercontent.com/60225428/106822474-d3abe800-6644-11eb-88c2-22380cee410b.png)