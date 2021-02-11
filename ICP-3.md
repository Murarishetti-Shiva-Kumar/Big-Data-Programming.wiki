# Lesson Plan3: Hadoop MapReduce and Hadoop Distributed File System (HDFS)

## 1. Matrix Multiplication in Map Reduce
1.Create Java project in Eclipse and import the required external Jars from usr/hadoop/lib and from usr/hadoop/client.

2.Then create the necessary class files(Map, Reduce, MatrixMultiplication)

3.Export the project as jar file.

4.For Matrix multiplication we require two matrices as inputs

![image](https://user-images.githubusercontent.com/60225428/107600704-1bed7c00-6bea-11eb-8223-e055196294ae.png)

![image](https://user-images.githubusercontent.com/60225428/107600721-290a6b00-6bea-11eb-9d1a-23145b5f7597.png)

![image](https://user-images.githubusercontent.com/60225428/107600731-33c50000-6bea-11eb-92ae-f74690e245e2.png)

5.Then execute the jar file using the following command.

![image](https://user-images.githubusercontent.com/60225428/107600602-dc269480-6be9-11eb-8a13-fd015c716967.png)

![image](https://user-images.githubusercontent.com/60225428/107600781-56efaf80-6bea-11eb-8b7f-fce8dd50b7be.png)

<b>Implementation: Matrix Multiplication using Vector addition </b>

1.The order of the matrices are set in the main method as mxn and nxp inside the main method to the configuration.

![image](https://user-images.githubusercontent.com/60225428/107603509-96ba9500-6bf2-11eb-8afb-bb6d44ce8471.png)

2.Inside the mapper function the rows of the first matrix and the columns of the second matrix are retrieved, values are passed in a string separated by ",".

3.String starts with M it is an indication that it is from the Matrix M, String starts with N indicates Matrix N and from there the values of the name of the matrix,row,column,value (M,i,j,Mij) for Matrix M and (N,J,K,Njk) for Matrix N are calculated in a row.

4.After getting the values mentioned in the mapper the reducer takes the values and with the help of the starting value(M or N) it will create two hash maps for both the matrices.

![image](https://user-images.githubusercontent.com/60225428/107603533-ad60ec00-6bf2-11eb-9fd8-838d6486fcf5.png)

5.Then it performs the multiplication operation(Multiplication of row of the first matrix with the column of the second) and stores the values resulting to the positions in the respective i,k values(If a matrix is of the order mxn and another of nxp then the resultant will be of the order mxp).

## Bonus Question
### Breadth First Search in Graph using Map Reduce
![image](https://user-images.githubusercontent.com/60225428/107601006-0cbafe00-6beb-11eb-8c91-a3732b8d2060.png)

<b> Implementation:</b>

1.In mapper function input from the file is taken then separated by space or tab converting it to string and each character is passed into a string array.

2.It is splitted with respect to the column to make sure to visit every node is completed and the mapping will be done in the pairs of values and nodes.

3.In reducer phase it identifies the key value node and identifies the least distance value for each node, after that node gets completed the distances mapping of that one will be the next path of the next input file.

![image](https://user-images.githubusercontent.com/60225428/107601786-43921380-6bed-11eb-85d0-aef6aea0881f.png)

![image](https://user-images.githubusercontent.com/60225428/107601680-09287680-6bed-11eb-9f28-2845830b81df.png)
