# Lesson 1: Cloudera (configuration/Hue)
### Use the given datasets([shakespeare.txt](https://github.com/UMKC-APL-BigDataProgramming/big-data-icp-1-Murarishetti-Shiva-Kumar/files/5878092/shakespeare.txt),[word_list.txt](https://github.com/UMKC-APL-BigDataProgramming/big-data-icp-1-Murarishetti-Shiva-Kumar/files/5878108/word_list.txt))
![image](https://user-images.githubusercontent.com/60225428/105952489-401c5b00-6037-11eb-80b8-559340882e59.png)
### Load it in hadoop hdfs
Creating directory:

![image](https://user-images.githubusercontent.com/60225428/105952641-78239e00-6037-11eb-8bff-0b39f9e22be4.png)
![image](https://user-images.githubusercontent.com/60225428/105956262-27af3f00-603d-11eb-8846-b6b9b882e0d4.png)
Copying files from local to Hadoop hdfs:

![image](https://user-images.githubusercontent.com/60225428/105952757-a43f1f00-6037-11eb-9a9a-b8967fb94227.png)
![image](https://user-images.githubusercontent.com/60225428/105952912-e8caba80-6037-11eb-917b-d4dd5a001764.png)
![image](https://user-images.githubusercontent.com/60225428/105952985-09931000-6038-11eb-9478-eef3b0eb75c6.png)

### Use the second file and append it to the first file
![image](https://user-images.githubusercontent.com/60225428/105953015-19aaef80-6038-11eb-874a-af214a1ae1fc.png)

### Visualize file with Hue
First lines of the file:

![image](https://user-images.githubusercontent.com/60225428/105953116-43fcad00-6038-11eb-9650-01a0311668fc.png)

Last lines of the file:

![image](https://user-images.githubusercontent.com/60225428/105953153-50810580-6038-11eb-9ce2-b46246fd01aa.png)

### View the first and last lines (approximately 5) of merged dataset using appropriate hdfs commands
First lines of the file:

![image](https://user-images.githubusercontent.com/60225428/105953526-eae14900-6038-11eb-96bd-5beaa8b8bdb7.png)

Last lines of the file:

![image](https://user-images.githubusercontent.com/60225428/105953299-94740a80-6038-11eb-8926-881c1adc9054.png)

Renaming the appended file:

![image](https://user-images.githubusercontent.com/60225428/105953661-254ae600-6039-11eb-9568-342fb868b687.png)
![image](https://user-images.githubusercontent.com/60225428/105953698-385db600-6039-11eb-9e1f-0e6fcc3c07fb.png)

Copying the original first file to Hadoop hdfs:

![image](https://user-images.githubusercontent.com/60225428/105953756-562b1b00-6039-11eb-9639-f9af673fb2bb.png)
![image](https://user-images.githubusercontent.com/60225428/105953783-6216dd00-6039-11eb-97a6-310f853dd4bf.png)
### Create a new text file and load it into hdfs and try to append all three datasets
Creating new text file:

![image](https://user-images.githubusercontent.com/60225428/105953871-84105f80-6039-11eb-831d-c92609c8150d.png)

Merging the 3files into a single file:

![image](https://user-images.githubusercontent.com/60225428/105953987-b02be080-6039-11eb-948e-af4b24e7e26d.png)

getmerge - Takes a source directory and a destination file as input and concatenates files in src into the destination local file.

Destination local file:

![image](https://user-images.githubusercontent.com/60225428/105954318-216b9380-603a-11eb-86ed-00bb5435661a.png)

As the concatenated destination file got generated in the local file system. We have to move the file from local to Hadoop hdfs

![image](https://user-images.githubusercontent.com/60225428/105954392-36e0bd80-603a-11eb-9681-80bd5b6eed0a.png)

Final concatenated file in Hue
![image](https://user-images.githubusercontent.com/60225428/105956370-53322980-603d-11eb-8d68-680a1c6deaaf.png)