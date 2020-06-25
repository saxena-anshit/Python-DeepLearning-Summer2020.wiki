# Objectives
In this lesson, we will review Clustering
## Tasks
1. Apply K means clustering
2. Remove any null values by the mean.
3. Use the elbow method to find a good number of clusters with the KMeans algorithm
4. Calculate the silhouette score for the above clustering
5. Try feature scaling to see if it will improve the Silhouette score 
4. Apply PCA on the same dataset.
## K means without scaling and PCA 
### Finding null values
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP6/null1.JPG)
### Removing null values by the mean
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP6/null2.JPG)
### Elbow Method to get a good number of clusters - in this case 2
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP6/s1.JPG)
### Clustering
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP6/clusters.png)
### K means with Scaling and PCA
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP6/scaler.JPG)
### Handling null values by replacing by the mean
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP6/null3.JPG)
### Getting the score Scaling+PCA+Kmeans
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP6/s2.JPG)
### Clsutering visualization
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP6/clusters2.png)

### In this case, only Kmeans performed better than Scaling+PCA+Kmeans as it got better silhouette score