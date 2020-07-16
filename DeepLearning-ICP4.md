# Objectives
In this lesson, we are going to discuss Image classification with CNN
## Tasks
1. Follow the instruction below and then report how the performance changed. (apply all at once)
* Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 128feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.Flatten layer.
* Dropout layer at 20%.
* Fully connected layer with 1024units and a rectifier activation function.
* Dropout layerat 20%.
* Fully connected layer with 512units and a rectifier activation function.
* Dropoutlayer at 20%.
* Fully connected output layer with 10 units and a Softmax activation functionDid the performance change?
2. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not
3.Visualize Loss and Accuracy using the history object
Bonus QuestionProgramthe question 2 using the saved model (.h5 model)
## Task 1
### The three mistakes are input dimension value, output layer neurons and activation function
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP3/1_1.JPG)
### The plots of loss and accuracy using history object and predictions
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP3/1_2.JPG)
## Task 2
### Adding an embedded layer
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP3/2_1.JPG)
### The plots of loss and accuracy using history object and predictions
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP3/2_2.JPG)
### There was a slight change while using an embedded layer
## Task 3
### Getting 20_NewsGroup dataset
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP3/3_1.JPG)
### Without Embedding layer model and predictions
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP3/3_2.JPG)
### The plots of loss and accuracy using history object
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP3/3_3.JPG)
### With Embedding layer
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP3/3_4.JPG)
### The plots of loss and accuracy using history object  and predictions
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/LD_ICP3/3_5.JPG)
