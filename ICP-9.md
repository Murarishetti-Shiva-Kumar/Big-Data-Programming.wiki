# Lesson Plan9: Apache Spark II
### Configurations

Add required library dependencies to the build.sbt file.

![image](https://user-images.githubusercontent.com/60225428/112419346-41959700-8cf9-11eb-9931-8d52f4afa58e.png)

## K-Means Clustering Algorithm

K-means is an unsupervised centroid-based algorithm, or a distance-based algorithm, where we calculate the distances to assign a point to a cluster. In K-Means, each cluster is associated with a centroid. The main objective of the K-Means algorithm is to minimize the sum of distances between the points and their respective cluster centroid. First it starts with a first group of randomly selected centroids, which are used as the beginning points for every cluster, and then performs repetitive calculations in order to optimize the positions of the centroids.

1. Number of clusters are selected randomly taken as k value

2. Number of inputs range is also randomly selected

![image](https://user-images.githubusercontent.com/60225428/112419764-faf46c80-8cf9-11eb-8d49-20bc42847c02.png)

3. Removing all the headers

![image](https://user-images.githubusercontent.com/60225428/112419838-1d868580-8cfa-11eb-89a0-cb89883a3f9f.png)

4. Cluster the data into into three classes using kmeans

![image](https://user-images.githubusercontent.com/60225428/112419927-4444bc00-8cfa-11eb-979b-70662c6a19b8.png)

5. classify the observations into clusters by calculating the mean square error and centroids of the each cluster are calculated

![image](https://user-images.githubusercontent.com/60225428/112419975-5e7e9a00-8cfa-11eb-90c9-4fb49c442799.png)

<b> output is as follows: </b>

![image](https://user-images.githubusercontent.com/60225428/112420222-dc42a580-8cfa-11eb-9c8d-6461464ebefe.png)

## Merge Sort Algorithm

It works on the principle of Divide and Conquer. Merge sort repeatedly breaks down a list into several sublists until each sublist consists of a single element and merging those sublists in a manner that results into a sorted list.

1. Method merge sort which takes a list as input and it splits the list to the center until the center element becomes 0

2.The value of n becomes the length of list divided by 2

3.After the split the input becomes two sets of lists the right list and the left list and the merge sort method will be called to both and finally the outputs of the two merge sort methods will be combined as a single list

![image](https://user-images.githubusercontent.com/60225428/112421905-ff228900-8cfd-11eb-9d12-4820126b1820.png)

<b> Input & Output: </b>

![image](https://user-images.githubusercontent.com/60225428/112421960-1a8d9400-8cfe-11eb-9c5d-aa8760deab0a.png)

## DepthFirst Search

The Depth First Search (DFS) is an algorithm for traversing or searching tree or graph data structures which uses the idea of backtracking. It explores all the nodes by going forward if possible or uses backtracking. It helps us to identify whether there is any path between any two nodes. It starts at the child of one node until it reaches another node

1. Input taken is

![image](https://user-images.githubusercontent.com/60225428/112422398-d222a600-8cfe-11eb-958f-bb4a20f98594.png)

Internally, 1 has a connection with 7 and 9 and 7 has it with 1 and 8 and 8 has it with 7 and 9 and 9 has it with 1 and 8

![image](https://user-images.githubusercontent.com/60225428/112422277-9e478080-8cfe-11eb-8734-23c9d90c9715.png)

2. Input is starts with 1 which is passed in to a DFS method there will be one more method called DFS0 inside DFS which is a recursive function.

3. Function goes to another node once if a node is already visited once it is visited it goes to the next node

![image](https://user-images.githubusercontent.com/60225428/112422517-072ef880-8cff-11eb-969c-e0df1e65ca91.png)

4. output is the list of the nodes taken in the reverse order

![image](https://user-images.githubusercontent.com/60225428/112422600-275eb780-8cff-11eb-8847-1103cda5fc4d.png)