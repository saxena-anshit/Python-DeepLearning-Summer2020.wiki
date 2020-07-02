# Objectives
In this lesson, we will start with basic Deep Learning
## Tasks
1. Use the use case in the class:
a. Add more Dense layers to the existing code and check how the accuracy changes.
2. Change the data source to Breast Cancer dataset * available in the source folder and make required changes
3. Normalize the data before feeding the data to the model and check how the normalization change your accuracy
## Results
### On diabetes data set
| | Without normalization | With Normalization |
| ------ | ------ | ------ |
| With 1 layer | Loss: 0.57 Acc: 0.72 | Loss: 0.45 Acc: 0.8 | 
| With 2 layers | Loss: 0.56 Acc: 0.71 | Loss: 0.46 Acc: 0.76 | 
### On breastcancer data set
| | Without normalization | With Normalization |
| ------ | ------ | ------ |
| With 1 layer | Loss: 0.29 Acc: 0.92 | Loss: 0.21 Acc: 0.96 | 
| With 2 layers | Loss: 0.17 Acc: 0.95 | Loss: 0.4 Acc: 0.97 | 