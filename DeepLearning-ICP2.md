# Objectives
In this lesson, we will learn Neural Network, Backpropagation, Activation Function, Linear Regression, Cost/Loss Functions, Gradient Descent (Optimization Algorithm), and Learning Rate.
## Tasks
1. Using the history object in the source code, plot the loss and accuracy for both training data and validation data. 
2. Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data
3. We had used 2 hidden layers and Relu activation. Try to change the number of hidden layers and the activation to tanh or sigmoid and see what happens 
4. Run the same code without scaling the images, how the accuracy changes?
## Task 1
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/1.JPG)
## Task 2
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/2.JPG)
## Task 3
### Source Code - having 2 hidden layers with Relu as activation function and 20 Epochs
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/3_1.JPG)
### New Code - having 3 hidden layers with sigmoid as activation function and 30 Epochs
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/3_2.JPG)

| | With Relu (2 layers and 20 Epochs) | With Sigmoid (3 layers and 30 Epochs)  |
| ------ | ------ | ------ |
| **LOSS** | 0.13 | 0.15 | 
| **Accuracy** | 0.982 | 0.973 | 
| **Plots** | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/4_1.JPG) | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/4_2.JPG) |
### Task 4
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/4_1.JPG)
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/4_3.JPG)
| | With Scaling | Without Scaling |
| ------ | ------ | ------ |
| **LOSS** | 0.13 | 0.6 | 
| **Accuracy** | 0.982 | 0.977 | 
| **Plots** | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/4_1.JPG) | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP2/4_3.JPG) | 
