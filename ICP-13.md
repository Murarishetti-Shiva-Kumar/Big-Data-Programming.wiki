## Lesson Plan13: Graph Frames and GraphX Algorithms

## Lesson Plan Description: Distributed Collection of Data

### Part – 1:

GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. It aims to provide both the functionality of GraphX and extended functionality taking advantage of Spark DataFrames. This extended functionality includes motif finding, DataFrame-based serialization, and highly expressive graph queries.

![image](https://user-images.githubusercontent.com/60225428/116456238-a461dd00-a827-11eb-9b8d-83b2b26d34ad.png)

### 1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

![image](https://user-images.githubusercontent.com/60225428/116456389-d7a46c00-a827-11eb-9da6-d54169ac2850.png)

![image](https://user-images.githubusercontent.com/60225428/116456452-ed199600-a827-11eb-9710-e14b23b630c3.png)

![image](https://user-images.githubusercontent.com/60225428/116456508-fb67b200-a827-11eb-9801-e26c759c0533.png)

![image](https://user-images.githubusercontent.com/60225428/116456554-0589b080-a828-11eb-9973-89dbe39f5e66.png)

### 2. Triangle Count

Triangle count do compute the number of triangles passing through each vertex. The algorithm for the triangle cout is as follows:

* First, Computes set of neighbors for each vertex
* For each edge it computes intersection of sets and sends the count to both vertices.
* Then Compute the sum at each vertex and then we divide by two since each triangle is counted twice. In this below code we have used trianglecount.run() to remove if any duplicates or any self edges are there.

![image](https://user-images.githubusercontent.com/60225428/116456818-4da8d300-a828-11eb-9820-7c45c3afc616.png)

![image](https://user-images.githubusercontent.com/60225428/116456612-13d7cc80-a828-11eb-9f5d-21eb9c3804e5.png)

### 3. Find Shortest Paths w.r.t. Landmarks

Shortest path algorithms are usually greedy in nature. at the first step calculate the distance between current node to next node. move the pointer with weight added to all neighbor nodes. keep doing the same until the result node is arrived. having sum of values between all nodes, we should be able to find out shortest of all paths until the last node is met.

![image](https://user-images.githubusercontent.com/60225428/116456908-687b4780-a828-11eb-9d83-4ba376b62e99.png)

![image](https://user-images.githubusercontent.com/60225428/116456952-7335dc80-a828-11eb-87c7-7fe1f6db04cb.png)

### 4. Apply Page Rank algorithm on the dataset.

Page rank algorithm is the algorithm used by google search to rank weights in their search engines and this is named after larry page. PageRank works by counting the number and quality of links to a page to determine a rough estimate of how important is the website.In this below code we run the page rank until convergence to tolerance and then displaying the final results.

![image](https://user-images.githubusercontent.com/60225428/116457096-9cef0380-a828-11eb-9925-206d48a5a6b2.png)

![image](https://user-images.githubusercontent.com/60225428/116457056-8fd21480-a828-11eb-8f00-33ae2ce4cee7.png)

![image](https://user-images.githubusercontent.com/60225428/116457249-c445d080-a828-11eb-9e29-789fbfa6ee6b.png)

### 5. Save graphs generated to a file.

In this below code the created graphs are saved into the csv files

![image](https://user-images.githubusercontent.com/60225428/116457614-3b7b6480-a829-11eb-8085-7111c861a624.png)

![image](https://user-images.githubusercontent.com/60225428/116457549-27376780-a829-11eb-879f-e030ebabb19f.png)

### Bonus:

### 1. Apply Label Propagation Algorithm

It is a semi-supervised algorithm that assigns labels to previously unlabeled data points. That is what we call as Label Propagation. Initially, a (generally small) subset of the data points has labels. Afterwards, those labels propagate to further unlabeled points throughout the algorithm.

![image](https://user-images.githubusercontent.com/60225428/116457664-4afaad80-a829-11eb-903e-fccbedb209d4.png)

![image](https://user-images.githubusercontent.com/60225428/116457301-d889cd80-a828-11eb-9353-17cbd2f7a96b.png)

![image](https://user-images.githubusercontent.com/60225428/116457816-7ed5d300-a829-11eb-9e31-e25913d4fbf1.png)

### 2. Apply BFS algorithm

Breadth-first search is an algorithm for traversing tree or graph data structures and it starts at the tree root, and explores all of the neighbor nodes at the present depth prior to moving on to the nodes at the next depth level. The below code in which we have executed the bfs tree on the id column.

![image](https://user-images.githubusercontent.com/60225428/116457964-adec4480-a829-11eb-82be-b4531f146a49.png)

![image](https://user-images.githubusercontent.com/60225428/116457932-a036bf00-a829-11eb-8d31-2b194f26db8a.png)
