## Lesson Plan14: Apache Spark MLIB

### Apache Spark MLIB

* MLlib is Spark’s scalable machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives

* As organizations create more diverse and more user-focused data products and services, there is a growing need for machine learning, which can be used to develop personalization's, recommendations, and predictive insights. Traditionally, data scientists are able to solve these problems using familiar and popular tools such as R and Python. But as organizations amass greater volumes and greater varieties of data, data scientists are spending a majority of their time supporting their infrastructure instead of building the models to solve their data problems.

* To help solve this problem, Spark provides a general machine learning library -- MLlib -- that is designed for simplicity, scalability, and easy integration with other tools. With the scalability, language compatibility, and speed of Spark, data scientists can solve and iterate through their data problems faster.

### 1. Classification:

### a. Naïve Bayes

In machine learning we are often interested in selecting the best hypothesis (h) given data (d).

In a classification problem, our hypothesis (h) may be the class to assign for a new data instance (d).

One of the easiest ways of selecting the most probable hypothesis given the data that we have that we can use as our prior knowledge about the problem. Bayes’ Theorem provides a way that we can calculate the probability of a hypothesis given our prior knowledge. Bayes’ Theorem is stated as: P(h|d) = (P(d|h) * P(h)) / P(d).

![image](https://user-images.githubusercontent.com/60225428/117097446-3f2f4f80-ad31-11eb-9ada-948a824dc75b.png)

![image](https://user-images.githubusercontent.com/60225428/117097510-79005600-ad31-11eb-9f6a-068968d5db77.png)

### b. Decision Tree

A decision tree is a decision support tool that uses a tree-like model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm that only contains conditional control statements.

Decision trees are commonly used in operations research, specifically in decision analysis, to help identify a strategy most likely to reach a goal, but are also a popular tool in machine learning.

![image](https://user-images.githubusercontent.com/60225428/117097594-b06f0280-ad31-11eb-9789-23538e9b172a.png)

![image](https://user-images.githubusercontent.com/60225428/117097651-d3011b80-ad31-11eb-8dc1-2d32dad9688c.png)

### c. Random Forest

Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks that operates by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.

![image](https://user-images.githubusercontent.com/60225428/117097704-fa57e880-ad31-11eb-943c-16e34f54df8b.png)

![image](https://user-images.githubusercontent.com/60225428/117097749-1fe4f200-ad32-11eb-976e-13179d7a4038.png)

### 2. Clustering:

### a. KMeans

* k-means clustering is a method of vector quantification, originally from signal processing, that is popular for cluster analysis in data mining.
* k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.
* k-Means minimizes within-cluster variances (squared Euclidean distances), but not regular Euclidean distances, which would be the more difficult Weber problem: the mean optimizes squared errors, whereas only the geometric median minimizes Euclidean distances.

![image](https://user-images.githubusercontent.com/60225428/117097854-6df9f580-ad32-11eb-9afe-ec287961a8bd.png)

![image](https://user-images.githubusercontent.com/60225428/117097962-be715300-ad32-11eb-9740-f1e3c300654a.png)

### 3. Regression:

### a. Linear Regression

In statistics, linear regression is a linear approach to modeling the relationship between a scalar response (or dependent variable) and one or more explanatory variables (or independent variables). The case of one explanatory variable is called simple linear regression.

![image](https://user-images.githubusercontent.com/60225428/117098030-f4aed280-ad32-11eb-84b3-0ffb70084da1.png)

![image](https://user-images.githubusercontent.com/60225428/117098107-2031bd00-ad33-11eb-8161-edb3fc2cb9e6.png)

![image](https://user-images.githubusercontent.com/60225428/117098146-3dff2200-ad33-11eb-8dfd-7c70de7c0278.png)

### b. Logistic Regression

Logistic regression is a statistical model that in its basic form uses a logistic function to model a binary dependent variable, although many more complex extensions exist. In regression analysis, logistic regression (or logit regression) is estimating the parameters of a logistic model (a form of binary regression).

![image](https://user-images.githubusercontent.com/60225428/117098200-6c7cfd00-ad33-11eb-92fe-4d459f349897.png)

![image](https://user-images.githubusercontent.com/60225428/117098261-90d8d980-ad33-11eb-970f-0e8cc03277a0.png)
