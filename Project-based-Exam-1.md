# Q4 
Use the dataset spam.csv and apply classification on that. Description of the dataset:
* The dataset is Spam Datasetand has two columns
1. class 
2. text
* You  need  to  initially  clean  the  text  data  and  apply  the  techniques  we have learned  for transforming the text data into a numeric format (TFIDF, Count_Vectorizer)
* Evaluate the model and try to interpret the result

### What do vectorizers do?
Vectorizers are used to convert text to numeric format for pre-processing of data and feature extraction.
### Vectorizers used in this question
1. Countvectorizer
2. TFIDF vectorizer

Both are a part of scikit-learn, a machine learning library for python.

**Count vectorizer produces term counts, on the other hand, the TF-IDF vectorizer produces term counts * inverse of document counts. Therefore CountVectorizer gives int values and TF-IDFVectorizer gives float values.**

## Cleaning the dataset
### Initial dataset
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-1/screenshots-q4/q4%20data%20without%20cleaning.JPG)
### After Binary Classification
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-1/screenshots-q4/q4%20binary%20classification.JPG)
### After Stopword removal
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-1/screenshots-q4/q4%20stopword%20removal.JPG)
### Applying Countvectorizer and TFIDF vectorizer
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-1/screenshots-q4/q4%20applying%20cv.JPG)
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/Project-1/screenshots-q4/q4%20applying%20tv.JPG)
### For the purpose of classification I used two models - Multinomial Naive Bayes and SVM (Linear, Polynomial and Sigmoid)
| | With CountVectorizer | With TFIDFVectorizer |
| ------ | ------ | ------ |
| MultinomialNB | 0.9757847533632287 | 0.968609865470852 | 
| Linear SVM | 0.9820627802690582 | 0.9802690582959641 | 
| Poly SVM | 0.9408071748878923 | 0.9399103139013453 |
| Sigmoid SVM | 0.9802690582959641 | 0.97847533632287 |
### Observations - For this particular data set
* CountVectorizer performed better across all the models than TFIDFVectorizer
* SVM performed better than Multinomial Naive Bayes
* Linear SVM performed best

### Video Link for Q4 - 