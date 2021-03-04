# Lesson Plan6: Parallel Indexing: Solr and Lucene

### 1. Film Dataset
* Keyword matching
* Wildcard matching
* Proximity matching
* Range searches
* Fuzzy logic

<b> Creation/generation of instance & Collection</b>

1.Generate instance for films

"solrctl instancedir --generate /tmp/films"

![image](https://user-images.githubusercontent.com/60225428/109894856-d275d700-7c53-11eb-9c10-a1dfacead5f2.png)

2.Edit the schema.xml created with the instance generation inside the configuration folder to change the attributes based on the dataset given. The data types remain as usual for like the normal query based system. In this case the overall attribute is taken as a float attribute. Just keep the flag required as true only for the unique key.(reviewerID) in this case.

![image](https://user-images.githubusercontent.com/60225428/109894928-f46f5980-7c53-11eb-99e3-2a736e2b4dc0.png)

“gedit /tmp/films/conf/schema.xml”

![image](https://user-images.githubusercontent.com/60225428/109895006-1f59ad80-7c54-11eb-927c-bd43122c36ed.png)

3.Set the unique Id to the required attribute.

![image](https://user-images.githubusercontent.com/60225428/109895699-4664af00-7c55-11eb-9220-1cf90b1bccbc.png)

4.Now, let us upload the contents of instance directory to Zookeeper.

"solrctl instancedir --create films /tmp/films"

![image](https://user-images.githubusercontent.com/60225428/109895794-79a73e00-7c55-11eb-9d22-9596644310f9.png)

5.Lets create new collection

"solrctl collection --create films"

![image](https://user-images.githubusercontent.com/60225428/109895936-ba9f5280-7c55-11eb-987d-2874bcd0da82.png)

6.Open the solr browser in the web browser and select the created collection on the leftside dropdown and go into the documents in the collection

![image](https://user-images.githubusercontent.com/60225428/109896124-0a7e1980-7c56-11eb-83af-1b2c6ccab9de.png)

7. select the document type to csv. Then copy paste all the data inside the dataset into the documents field and submit the document

![image](https://user-images.githubusercontent.com/60225428/109896279-43b68980-7c56-11eb-9bc9-ffc9e30a5bc4.png)

![image](https://user-images.githubusercontent.com/60225428/109896318-55982c80-7c56-11eb-89c2-3d387e6e17e0.png)

<b> Keyword Matching </b>

It returns the data only if the query parameter exactly matches with the field data.

1.Searching a keyword “Michael” in the data set.

![image](https://user-images.githubusercontent.com/60225428/109896892-639a7d00-7c57-11eb-9eea-1749e51b3f58.png)

2.Searching a phrase in the dataset.

![image](https://user-images.githubusercontent.com/60225428/109896921-70b76c00-7c57-11eb-9a1d-122dc736f457.png)

3.Searching at a time for two different values using “and” operation.

![image](https://user-images.githubusercontent.com/60225428/109896954-86c52c80-7c57-11eb-9632-fa0a45e1e439.png)

4.Performing AND & OR operation.

![image](https://user-images.githubusercontent.com/60225428/109896979-95134880-7c57-11eb-8ec0-a0ffa57e063e.png)

<b>Wildcard matching </b>

It returns all the data from the field mentioned in the query, if it contains the query parameter.

1.Searching all instances of the keyword Michael in the name attribute

![image](https://user-images.githubusercontent.com/60225428/109897083-c68c1400-7c57-11eb-87f3-e1e001d90d58.png)

2.Returns all the instances where the reviewText string starts with “Not” and ends with “vibration”.

![image](https://user-images.githubusercontent.com/60225428/109897127-d99ee400-7c57-11eb-8e75-1bf88af24cc4.png)

<b>Inference </b>

Here it can be observed that keyword matching is the subset of the wildcard matching.

<b>Proximity matching </b>

It identifies if the attribute mentioned in the query has the keywords with the proximity factor provided.

1.Returns all records whose summary has good in the range of 4.

![image](https://user-images.githubusercontent.com/60225428/109897265-11a62700-7c58-11eb-81f3-e49610076ffa.png)

<b>Boost </b>

1.It gives importance to the attributes which has a boosting factor. The boosting factor taken in this case is 1.5 but in fact this is a variable factor it can be 2,3,5 etc.

![image](https://user-images.githubusercontent.com/60225428/109897385-3d291180-7c58-11eb-8cee-71d5132c6160.png)

<b>Range searches </b>

It gives the results whose attribute value falls in the range mentioned.

1.Finds all the data whose overall rating is between 3 to 4 includes 3 and 4.

![image](https://user-images.githubusercontent.com/60225428/109897486-63e74800-7c58-11eb-9849-ecc9b52286fe.png)

2.Finds all the data whose overall rating is less than or equal to 4

![image](https://user-images.githubusercontent.com/60225428/109897521-72cdfa80-7c58-11eb-8249-0668fe3a9dfb.png)

3.Finds all the data whose overall rating is greater than or equal to 4

![image](https://user-images.githubusercontent.com/60225428/109897572-8a0ce800-7c58-11eb-9f55-eb2f9300b245.png)

4.Finds all the data whose overall rating is not equal to 5

![image](https://user-images.githubusercontent.com/60225428/109897848-eec84280-7c58-11eb-85b0-97f9a98d98a7.png)

5.Returns all the data that contains the overall field

![image](https://user-images.githubusercontent.com/60225428/109897922-0bfd1100-7c59-11eb-80f2-5b74b6f6c59c.png)

<b>Fuzzy logic </b>

It gives the results if the attribute has an approximate value that is mentioned in the query parameters.

1.It gives all the results with the reviewer name like “daze”

![image](https://user-images.githubusercontent.com/60225428/109898037-35b63800-7c59-11eb-99fd-d1e37a9fac4d.png)

### 2. Books Dataset
* Execute any 5 queries on the given dataset

1.Generate instance for Books

"solrctl instancedir --generate /tmp/books"

![image](https://user-images.githubusercontent.com/60225428/109899465-8890ef00-7c5b-11eb-92ce-84073c9801d5.png)

2.Edit the schema.xml created with the instance generation inside the configuration folder to change the attributes based on the dataset given. The data types remain as usual for like the normal query based system. In this case the overall attribute is taken as a float attribute. Just keep the flag required as true only for the unique key.(id) in this case.

![image](https://user-images.githubusercontent.com/60225428/109899608-b9712400-7c5b-11eb-8fd2-12c7de80218d.png)

“gedit /tmp/books/conf/schema.xml”

![image](https://user-images.githubusercontent.com/60225428/109899529-9d6d8280-7c5b-11eb-8832-4f9d36b5921b.png)

* Here the pricebook is taken as float type and bookinStock is taken as Boolean

3.Set the unique Id to the required attribute.

![image](https://user-images.githubusercontent.com/60225428/109899716-e4f40e80-7c5b-11eb-8adf-d61e6512660c.png)

4.Now, let us upload the contents of instance directory to Zookeeper.

"solrctl instancedir --create books /tmp/books"

![image](https://user-images.githubusercontent.com/60225428/109899799-035a0a00-7c5c-11eb-8f4c-ba62ec9380bd.png)

5.Lets create new collection

"solrctl collection --create books"

![image](https://user-images.githubusercontent.com/60225428/109899885-208ed880-7c5c-11eb-814d-44881e1e3139.png)

6.Open the solr browser in the web browser and select the created collection on the leftside dropdown and go into the documents in the collection

![image](https://user-images.githubusercontent.com/60225428/109899939-2edcf480-7c5c-11eb-8d51-24d48a0daefb.png)

7. select the document type to csv. Then copy paste all the data inside the dataset into the documents field and submit the document

![image](https://user-images.githubusercontent.com/60225428/109899973-3a302000-7c5c-11eb-811d-bfd62a6eeb70.png)

<b>Sort </b>

It sorts based on the attribute mentioned in the sort in the order (asc or desc) as mentioned in the sort parameter.

1.Gives the results of all the records with category book and pricebook in the descending order q=> “catbook”:”book” ; sort=> pricebook desc

![image](https://user-images.githubusercontent.com/60225428/109900774-84fe6780-7c5d-11eb-8fd3-8bb100b47637.png)

<b>Filter </b>

It helps in combining the queries.

1.Returns the data with catbook like ”book” and pricebook equals to 7.99

![image](https://user-images.githubusercontent.com/60225428/109900863-a6f7ea00-7c5d-11eb-90be-2007920d4b9a.png)

<b>Fuzzy Logic </b>

1.Returns the data that matches the genre_s: fantasy

![image](https://user-images.githubusercontent.com/60225428/109901005-e1fa1d80-7c5d-11eb-8cb6-3eb45b7d3cd9.png)

2.Identifies if there are any books in stock

![image](https://user-images.githubusercontent.com/60225428/109901065-fc33fb80-7c5d-11eb-81d6-eddec8540caf.png)

3.Books with author name george

![image](https://user-images.githubusercontent.com/60225428/109901105-11108f00-7c5e-11eb-81ae-abfd00a86e89.png)

4.series_t exactly matches "A Song of Ice and Fire"

![image](https://user-images.githubusercontent.com/60225428/109901206-461ce180-7c5e-11eb-887d-1897c47682f7.png)

<b>Boost </b>

1.Books which genre “scifi” or “fantasy” with a boosting factor and the pricebook with overall 7 or 8.

![image](https://user-images.githubusercontent.com/60225428/109901303-71073580-7c5e-11eb-995a-3417227405bb.png)

2.Books with price 5.99 and genre fantasy

![image](https://user-images.githubusercontent.com/60225428/109901344-83816f00-7c5e-11eb-9e66-058907bb0942.png)

<b>Range </b>

1.Books with price 3 to 8

![image](https://user-images.githubusercontent.com/60225428/109901392-998f2f80-7c5e-11eb-8a75-2f9276da5a35.png)

The schemas and commands can be found in file: https://github.com/Murarishetti-Shiva-Kumar/Big-Data-Programming/blob/main/ICP%206/Commands.txt