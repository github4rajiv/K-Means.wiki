**Algorithm with mathematical notations and diagrams**

K-Means Clustering algorithm is an idea, in which there is need to classify the given data set into K clusters, the value of K (Number of clusters) is defined by the user which is fixed. In this first the centroid of each cluster is selected for clustering and then according to the chosen centriod, the data points having minimum distance from the given cluster, is assigned to that particular cluster. Euclidean Distance is used for calculating the distance of data point from the particular centroid. This algorithm consists of four steps:
 1. Initialization In this first step data set, number of clusters and the centroid that we defined for each cluster.
 2. Classification The distance is calculated for each data point from the centroid and the data point having minimum distance from the centroid of a cluster is assigned to that particular cluster.
 3. Centroid Recalculation Clusters generated previously, the centroid is again reputably calculated means recalculation of the centroid. 
4. Convergence Condition Some convergence conditions are given as below: 
4.1 Stopping when reaching a given or defined number of iterations.
4.2 Stopping when there is no exchange of data points between the clusters.
4.3 Stopping when a threshold value is achieved. 
5. If all of the above conditions are not satisfied, then go to step 2 and the whole process repeat again, until the given conditions are not satisfied. 
Main advantages: 
1. K-means clustering is very Fast, robust and easily understandable. If the data set is well separated from each other data set, then it gives best results. 
2. The clusters do not having overlapping character and are also non-hierarchical in nature. 
Main disadvantages: 
1. In this algorithm, complexity is more as compared to others . 
2. Need of predefined cluster centres. 
3. Handling any of empty Clusters: One more problem with K-means clustering is that empty clusters are generated during execution, if in case no data points are allocated to a cluster under consideration during the assignment phase

**Standard algorithm**


![](https://upload.wikimedia.org/wikipedia/commons/e/ea/K-means_convergence.gif)