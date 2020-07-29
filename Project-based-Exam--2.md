# REPORT

## INTRODUCTION
This project was a group collaboration over Deep Learning modules in Python.

| Team Members |
| ------------ |
| Anh Nguyen |
| Daylan Quinn |
| Omer Khan |
| Anshit Saxena |
| Srichakradhar Nagireddy |


## OBJECTIVES

The first objective was to implement text classification on a review’s sentiment dataset using a CNN model.  With the addition of embedding in the model and dropout, the model improved accuracy and overcame overfitting. A CNN model was implemented using a Functional model in Keras.

The third Objective was to create an LSTM model on 10 Monkey Species Dataset from kaggle. Comparison needs to be shown between the models trained with scaling of images and without scaling of images. Saving and loading the model to predict the images and check accuracy of the prediction

The fifth objective was to apply the autoencoder technique on the CIFAR-10 dataset and use a convolutional neural network to train a system that predicts the labels for each encoded image. The accuracy of this technique was to be compared with another technique where the model was trained with PCA and then the data was passed into the CNN. 

## APPROACHES/METHODS

The various approaches and methods used in the project involve the use of the deep learning module keras using various models to train/test data.

## WORKFLOW
The workflow of the project was split up between the five members of the group. We all worked over individual problems and shared them between the group. The discussion about each question is below.

# Q1

### Dataset
The data used in this problem was a train tsv file with 156060 lines.  It had columns of PhraseId, Phrase, and Sentiment.  The Phrase column was and Sentiment are the data we are concerned with.  The Phrase data was tokenized and placed into Word2Vec.  The goal was to train the model to use the Phrase data to predict Sentiment values.

![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/data_info.png)

### Exam Questions

A. Include Embedding layer in the design of your models and report if that leads to a better performance. 

In my original model, I created a cnn using the sequential model without embedding.  When the model ran without embedding, it had a lot higher loss and an accuracy around 60%.  When embedding was added it helped improve the loss and the accuracy to near 67%.  In my final model I created a Functional model that further improved the accuracy to nearly 68%.

![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/loss:accuracy.png)

B. Plot loss of the model and report if you see any overfitting problem

In the plot of loss and accuracy, you can see that the training accuracy gradually increases each epoch and the training loss decreases each epoch.  In my Sequential model I noticed overfitting in the sense that my training accuracy decreased and my training loss increased.  In the functional model the issue was not as bad, but still present.

C. What techniques you can apply to fix overfitting model

To fix the overfitting I applied a few dropout layers to get rid of the overfitting in the training.  In my functional model graphs you can see that the issue of overfitting has been removed.

![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/Q1_Acc.png)
![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/Q1_Loss.png)

MODEL SUMMARY
![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/model_summary.png)

PREDICTIONS
![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/predictions.png
)

Video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ff042cd9-1b2b-4c5c-9ec6-ac0700e41f54

# Q2

## Description of the dataset
20newsgroups includes 18000 posts on twenty different topics split into training and testing data sets

## EXAM QUESTIONS
Build a LSTM model for text classification on 20newsgroups data set and include an embedding layer to see how different the model performs with and without it. 
## EXPLANATION
The data was imported by using fetch_20newsgroups and splited into data and test sets. Tokenizer was constructed to fit on raw text documents. Input_data was obtained by pad_sequences. Then, the model was built with only one LSTM and Dense layer.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-1.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-2.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-3.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-4.png)

Since the model required 3-dimension layers, we had to reshape our training and testing set.
![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-5.png)

The accuracy result somehow was very consistent (.85) despite how many epochs there were and the loss value is gradually decreased.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-6.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-7.png)

After adding the embedding layer, the model did not require 3-d layers so that reshaping was no longer needed. There were some tradeoffs that even though the training time increased significantly, the accuracy result overall had improved (from .85 to greater than .9). Despite the performance difference, the value gap between training and testing score was not significant enough to indicate if there was overfitting in the model. Hence, the model performed better with the embedding layer added.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-8.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-9.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-10.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab2/pictures/Q2-11.png)

### Video Link - 
https://www.youtube.com/watch?v=Zu7RLnIBUVI&feature=youtu.be

# Q3
## Tasks
Report your classification result with and without doing scaling
Save the model and then predict on the test data.
## Code for preparing the dataset with Scaling
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/trainWscaling.JPG)
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/testWscaling.JPG)

## Code for preparing the dataset without Scaling
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/trainWOscaling.JPG)
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/testWOscaling.JPG)

## Result of the LSTM model with Scaling
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/accWscaling.JPG)

## Result of the LSTM model without Scaling
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/accWOscaling.JPG)

## Loss and Accuracy of the LSTM model with Scaling
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/plotsWscaling.JPG)

## Loss and Accuracy of the LSTM model without Scaling
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/plotsWOscaling.JPG)

## Saving the Model with the best validation accuracy score
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/savingModel.JPG)

## Prediction with the loaded model with Scaling
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/loadWscaling.JPG)
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-2/loadWOscaling.JPG)

### Conclusion
1. Preparing the dataset with scaling resulted in a better model.
2. The confusion matrix contains all the predictions by the model that was saved while training, and also shows whether the predictions were correct or not.

### Video Link - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=c7d46410-34f3-442a-a995-ac070144042c




# Q4 
## Text generation using LSTM
Text generation is one of the language modelling problems. A LSTM (Long Short Term Memory) model has a state-of-the architecture for modeling sequence to sequence problems especially, regarding the text generation, translation and prediction.
We will be using n-gram tokenization to train the LSTM to generate news headlines from the news headlines dataset.

### Load the dataset
It has 821 headlines from news articles in the last 15 years.
We load the csv files with Articles in their names and add the headlines to all_headlines array.

['Rhythm of the Streets: ‘We’re Warrior Women, and Yes, We Can Play’',
 'As Deficit Grows, Congress Keeps Spending',
 'Lesson in Select Bus Service',
 'Here’s the Real State of the Union',
 'Good Riddance to Chief Wahoo',
 'In South Africa, Facing ‘Day Zero’ With No Water',
 'How Trump’s Critics Should Respond',
 'A Republican Stalwart Sets Out on a Quest to Unseat Cuomo as Governor',
 '‘Beirut’ Trailer Was Supposed to Thrill. It Didn’t.',
 'Worker Who Sent Missile Alert Had Confused Drills for the Real Thing Before'
]

### Dataset preparation
#### Data Cleansing
As a part of data cleaning, we remove all the punctuation and convert all letters to lowercase.


```
['rhythm of the streets were warrior women and yes we can play',
 'as deficit grows congress keeps spending',
 'lesson in select bus service',
 'heres the real state of the union',
 'good riddance to chief wahoo',
 'in south africa facing day zero with no water',
 'how trumps critics should respond',
 'a republican stalwart sets out on a quest to unseat cuomo as governor',
 'beirut trailer was supposed to thrill it didnt',
 'worker who sent missile alert had confused drills for the real thing before'
]
```


#### Generating Sequence of N-gram Tokens
Language models need input as tokens. n-gram is a technique used to group the text into meaningful chunks so that they can be used for training.
Tokenization is the process of splitting sentences into words (tokens). We used a Tokenizer provided by Keras to convert words into tokens and then build the n-grams from the corpus (all words available in the data). It assigns numeric values to the words in corpus and converts each headline into a sequence of numbers and also creates sub sequences with incremental lengths.

```
[[753, 4],
 [753, 4, 1],
 [753, 4, 1, 228],
 [753, 4, 1, 228, 161],
 [753, 4, 1, 228, 161, 754],
 [753, 4, 1, 228, 161, 754, 84],
 [753, 4, 1, 228, 161, 754, 84, 7],
 [753, 4, 1, 228, 161, 754, 84, 7, 162],
 [753, 4, 1, 228, 161, 754, 84, 7, 162, 38],
 [753, 4, 1, 228, 161, 754, 84, 7, 162, 38, 48]]
```


#### Padding the Sequences and obtain Variables
To train the model, the input needs to have a consistent shape, which can be obtained by adding zeros to the inputs for the missing values. Padding is a process which helps us to achieve uniform length for the input.
The last word will be used as the label.
Remaining words will be used as the features.

### LSTMs for Text Generation
LSTM - The Long Short Term Memory network is trained on the padded sequences to generate text based on the input.

**Embedding Layer** is used to get more meaningful and better trained word representations.

**Dropout Layer** makes the model more regularized and prevents overfitting.

```
Model: "sequential_1"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
embedding_1 (Embedding)      (None, 16, 10)            25120     
_________________________________________________________________
lstm_1 (LSTM)                (None, 100)               44400     
_________________________________________________________________
dropout_1 (Dropout)          (None, 100)               0         
_________________________________________________________________
dense_1 (Dense)              (None, 2512)              253712    
=================================================================
Total params: 323,232
Trainable params: 323,232
Non-trainable params: 0
```


### Generating the text
We need to pre-process the input the same way we did the train data and use it to pass to the model to generate new text.
`seed_text`: We need to pass a seed text: a starting part of the prediction.
`next_words`: number of words expected to predict after seed text
`model`: the LSTM model trained
`max_sequence_len`: The maximum length of the sequences.

* United States Seem Farther Away As 2018
* President Trump You Is Me Should
* Donald Trump Aide Invited Behavior 2018
* India And China Part Opioids Helping Lure
* New York Is Minds Should It
* Science And Technology Giving Birth Security Serious Constructors
![loss](https://user-images.githubusercontent.com/1732922/88850785-d4595280-d1b9-11ea-9e8e-1e8c063bf906.png)


### Video Link for Q4 - 
https://drive.google.com/file/d/1PjU-feUzsuqGogrV8ugCGiqLEEUK11sg/view?usp=sharing

# Q5

![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/1.PNG)

### Dataset
The dataset used for this model was the CIFAR-10 dataset which consists of 60000 images of size 32x32 pixels. These images are equally divided into 10 category labels which include: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck. Of the 60000 total images, there are 50000 training images and 10000 test images. 

### Source codes
Source code for the autoencoder CNN can be found [here](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/Project_Exam_2/Q5/ProjectExam2_Question5_1.ipynb)

Source code for the PCA CNN can be found [here](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/Project_Exam_2/Q5/ProjectExam2_Question5_2.ipynb)

### Autoencoder CNN model
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/2.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/3.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/4.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/5.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/6.PNG)

### Autoencoder CNN prediction visualization
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/7.PNG)

### PCA CNN model
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/8.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/9.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/10.PNG)

### PCA CNN prediction visualization
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/11.PNG)

### Autoencoder accuracy and loss plots
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/autoencoderplots.PNG)

### Autoencoder CNN model accuracy and loss plots
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/autoencodercnnplots.PNG)

### PCA CNN model accuracy and loss plots
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/pcacnnplots.PNG)


### Autoencoder + CNN vs PCA + CNN 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/autoencodercnnscore.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/pcacnnscore.PNG)


As seen from the model accuracy and loss plots for both techniques and the final accuracy score for both, the PCA CNN resulted in a validation accuracy that was about 6% higher compared to the autoencoder cnn counterpart. This generally stays true regardless of how many times the models are and run and trained. The PCA CNN will generally do better. 


### Video link: https://drive.google.com/file/d/1gSgVZsze2PFfjmp-WITWKrtRRp-HOEQD/view?usp=sharing

