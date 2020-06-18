# Objectives
In this lesson, we will go into machine learning algorithms - Supervised Learning - Classification
## Tasks
1. Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?

2. Implement Naïve Bayes method using scikit-learn library

* Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kdUse train_test_split to create training and testing part

* Evaluate the model on testing part using score and classification_report(y_true, y_pred)

3. Implement linear SVM method using scikit library

* Use the same dataset above 

* Use train_test_split to create training and testing part 

* Evaluate the model on testing part using score and classification_report(y_true, y_pred)

* Which algorithm you got better accuracy? Can you justify why?
## Task 1:
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP4/Screenshots/task1C.JPG)
### Result - Yes, we should keep this feature due to the strong correlation with between the two.
## Task 2:
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP4/Screenshots/task2C.JPG)
## Task 3:
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP4/Screenshots/task3C.JPG)
### For this problem with this dataset, Naive Bayes worked better with 49% accuracy which is more than SVM's accuracy of 35%.