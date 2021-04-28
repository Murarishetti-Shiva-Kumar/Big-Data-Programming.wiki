## Lesson Plan12: Graph Frames and GraphX

## Lesson Plan Description: Distributed Collection of Data

### Part – 1:

Create the project and update the below dependencies for graphframes in the build.sbt file.

![image](https://user-images.githubusercontent.com/60225428/116462200-cd39a080-a82e-11eb-9c36-f9b7ae397b2e.png)

### 1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created. 

Here we are importing the two datasets stations.csv and trips.csv and we are also creating dataframes directly.

![image](https://user-images.githubusercontent.com/60225428/116462603-40dbad80-a82f-11eb-8f42-94b861cb2f1a.png)

![image](https://user-images.githubusercontent.com/60225428/116462699-5e107c00-a82f-11eb-970e-e47d414e6c0a.png)

![image](https://user-images.githubusercontent.com/60225428/116462764-754f6980-a82f-11eb-9725-44e9c766d492.png)

### 2. Concatenate chunks into list & convert to Data Frame

![image](https://user-images.githubusercontent.com/60225428/116463567-71701700-a830-11eb-8100-b0da1aa305dd.png)

![image](https://user-images.githubusercontent.com/60225428/116463615-85b41400-a830-11eb-99cb-18d769a5b79a.png)

### 3. Remove duplicates

Here in order to remove the duplicate data we are using the distinct function on the dockcount column of the station dataset. The distinct function here retrives the unique values for the particular column id and removes the duplicates present in the column. And by using DropDuplicates function we are removing the duplicates in the two dataframes.

![image](https://user-images.githubusercontent.com/60225428/116463842-cf046380-a830-11eb-96b1-b1f4729d149e.png)

![image](https://user-images.githubusercontent.com/60225428/116463906-e80d1480-a830-11eb-9fae-789ebe89946b.png)

### 4. Name Columns

![image](https://user-images.githubusercontent.com/60225428/116463970-fce9a800-a830-11eb-92d9-1c469c98d7ed.png)

![image](https://user-images.githubusercontent.com/60225428/116464064-1ee32a80-a831-11eb-9266-1b8b5b067770.png)

![image](https://user-images.githubusercontent.com/60225428/116464181-4639f780-a831-11eb-9f17-85a659fd9673.png)

### 5. Output Data Frame

![image](https://user-images.githubusercontent.com/60225428/116464971-3bcc2d80-a832-11eb-9210-ba179334c4bf.png)

![image](https://user-images.githubusercontent.com/60225428/116465018-4dadd080-a832-11eb-9c05-a530300248d6.png)

### 6. Create vertices, 7. Show some vertices, 8. Show some edges

We are renaming the columns in both the datasets. From below code we can see that the column 'name' of the station data is renamed to 'id' and from the trips table the columns 'start station' and 'end station' are renamed into 'src' and 'dest'. We are also creating vertices to the station dataset and edges to the trips dataset.

![image](https://user-images.githubusercontent.com/60225428/116466248-ded17700-a833-11eb-8945-5aa1d5c50cd2.png)

![image](https://user-images.githubusercontent.com/60225428/116466331-f90b5500-a833-11eb-9a80-93fe7078763e.png)

![image](https://user-images.githubusercontent.com/60225428/116466399-088a9e00-a834-11eb-96b1-0a031f7aadd8.png)

### 9. Vertex in-Degree

Here we are writing the code to display the in-degree in descending order with a limit 5.

![image](https://user-images.githubusercontent.com/60225428/116466557-4091e100-a834-11eb-976d-e00d82f51d74.png)

![image](https://user-images.githubusercontent.com/60225428/116466504-2d7f1100-a834-11eb-97bd-d61b49fb1f4c.png)

### 10.Vertex out-Degree

Here we are writing the code to display the out-degree in descending order with a limit 5.

![image](https://user-images.githubusercontent.com/60225428/116466764-83ec4f80-a834-11eb-8c33-1ccb7182d100.png)

![image](https://user-images.githubusercontent.com/60225428/116466872-a5e5d200-a834-11eb-92b5-01d5fe45805d.png)

### 11.Apply the motif findings.

In this code we are finding the motif as we are writing the pattern for the subgraph we haven taken as the product of a goes to product and vice versa. We are displaying the possibilities here.

![image](https://user-images.githubusercontent.com/60225428/116467003-d2015300-a834-11eb-88d9-35d1e245bc8a.png)

![image](https://user-images.githubusercontent.com/60225428/116466938-bac26580-a834-11eb-9fe0-001f6d3d25df.png)

### 12.Apply Stateful Queries.

This code is to find the motif by carrying state along the path.

![image](https://user-images.githubusercontent.com/60225428/116467107-ef362180-a834-11eb-9aae-f7dd36ec2cb5.png)

![image](https://user-images.githubusercontent.com/60225428/116467210-0e34b380-a835-11eb-880a-8308cc1881e2.png)

### 13.Subgraphs with a condition.

This is the code to retrieve all the data which has trip duration greater than 932.

![image](https://user-images.githubusercontent.com/60225428/116468188-2a852000-a836-11eb-84f6-4ac88436ffcf.png)

![image](https://user-images.githubusercontent.com/60225428/116468147-1e995e00-a836-11eb-9b08-8138e5192cf1.png)

### Bonus

### 1.Vertex degree

![image](https://user-images.githubusercontent.com/60225428/116468422-71731580-a836-11eb-99a7-5be71764de09.png)

![image](https://user-images.githubusercontent.com/60225428/116468530-94052e80-a836-11eb-9423-74b121eb88a8.png)

### 2. What are the most common destinations in the dataset from location to location?

This is the code to display the top 10 most common destinations.

![image](https://user-images.githubusercontent.com/60225428/116468656-c0b94600-a836-11eb-8183-e6a836269b09.png)

![image](https://user-images.githubusercontent.com/60225428/116468611-b008d000-a836-11eb-8b8f-cbae765e52d6.png)

### 3. What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

In this code we are creating the in and out degree views and selecting the indegree, outdegree and id and joining them with inclusion of ids. Then creating the view and selecting the id from the view as ordering indegree as ascending and outdegree as descending and displaying them.

![image](https://user-images.githubusercontent.com/60225428/116468897-142b9400-a837-11eb-9630-355bcebbf379.png)

![image](https://user-images.githubusercontent.com/60225428/116468958-24437380-a837-11eb-846b-3a0cf44642d3.png)

### 4.Save graphs generated to a file.

In this the created graphs are saved into the csv file in a specified location.

![image](https://user-images.githubusercontent.com/60225428/116469216-784e5800-a837-11eb-985e-ced16ebff844.png)

![image](https://user-images.githubusercontent.com/60225428/116469388-b8add600-a837-11eb-8d57-5b1aad909a05.png)