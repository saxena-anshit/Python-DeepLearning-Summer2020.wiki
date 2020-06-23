# Objectives
In this lesson, we will review regression techniques 

Regression techniques 
1.Linear Regression 
2.Multiple Regression
## Tasks
1. Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).
2. Create Multiple Regression for the “wine quality” dataset. In this dataset “quality” is the target label. Evaluate the model using RMSE and R2 score.
## Task 1
### Initial Values, Scatter and histogram
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/info%201.JPG)
### Initial number of values - 1460
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/scatter%201.JPG)
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/hist%201.JPG)
### After detecting and deleting outliers
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/info%202.JPG)
### Values reduced from 1460 to 1433
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/scatter%202.JPG)
## Task 2
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/null.JPG)
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/corr.JPG)
### Alcohol, sulphates and citric acid have the highest correlation with quality
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/newcorr.JPG)
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/model%201.JPG)
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP5/model%202.JPG)