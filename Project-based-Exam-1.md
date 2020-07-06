# REPORT

## INTRODUCTION
This project was a group collaboration over Machine Learning modules in Python.

| Team Members |
| ------------ |
| Anh Nguyen |
| Daylan Quinn |
| Omer Khan |
| Anshit Saxena |
| Srichakradhar Nagireddy |


## OBJECTIVES
The first objective consisted of dataset manipulation and a supervised method classification of our choice.
The second objective consisted of applying a K-means unsupervised method to a set of data.
The third objective consisted of creating a temperature prediction model and data visualization and evaluation. 
The fourth objective involves the cleanse of a dataset and model evaluation and interpretation after classification.
The fifth objective was to find a dataset online and apply Naive Bayes, SVM, and KNN and the data and then try SVM with linear and non-linear to see which gives a better report.

## APPROACHES/METHODS
The various approaches and methods used in the project involve both supervised and unsupervised methods of machine learning.

## WORKFLOW
The workflow of the project was split up between the five members of the group.  We all worked over individual problems and shared them between the group. The discussion about each question is below.

## Q1
### Description of the dataset

Time: Number of seconds elapsed between this transaction and the first transaction in the data set

V1-V28: Result  of  a  PCA  Dimensionality  reduction  to  protect  user  identities  and sensitive features

Random Forest Classifier was used

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/RandomForest.png)

After analysing the data set, we saw that there was imbalance from the number of instances between the two classes. The correlation matrix indicated that there was barely any connection between V features but all of them were more or less related to "amount" and "time" features. So, all of them were kept to train the model.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/libraryimport.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/dataanalysis.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/dataanalysis2.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/score.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/confusionmatrix.png)

The unbalanced would affect the accuracy of classifying the minor group since there was very little data in the minor group. Hence, we decided to deal with the unbalanced data by resampling the data set. The process of handling unbalanced data included randomly dropping out a number of instances in the major group and randomizing both groups together to get a new data set to train with. The result turned out with quite positive scores.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/handlingimbalance.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/createnewdata.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/score.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/Lab1/pictures/confusionmatrix.png)

### Video: https://www.youtube.com/watch?v=CJlt_HfRqhE&feature=youtu.be

## Q2
For the second question of the exam we had to use K-means clustering on a dataset
### DATASET 
The data being worked with in this question was a CSV with four columns of Customer_id, Age, Annual Income, and Spending score.  For the implementation of clustering, the data focused was Annual Income and Spending Score. 
### EXPLANATION  
To start we checked the data for null values of which there were none. After that the data data to be focused on was processed. From there a graph to visualize the data was created. Then an elbow graph to determine the number of clusters was created and displayed. The data showed 5 clusters would be optimal so then the data was trained with 5 clusters and then the silhouette score was produced as well as a final scatter plot with the clustered data shown.
### EXAM QUESTIONS 
a. The elbow method suggested the biggest change in the slope of the data was produced from 5 clusters

b. We produced a silhouette score of about 0.55 and the data did not need to be cleaned up after checking. A silhouette score of 0.55 tells us that the individual clusters are not too compact or dense as a score of 1 would be interpreted as dense clusters, but a score of 0 would indicate the clusters were too spread and not dense enough. I think around 0.5 indicates a healthy spread of the data in the clusters.

c. The clustering results indicate that the data was split well among 5 clustered groups that could be interpreted later for unsupervised machine learning purposes. Before the data was trained you could easily see the 5 clustered groups so I think that the end result was success in that the groups were clustered appropriately.
![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Python_Exam-1/Exam-1.2.jpg)

![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Python_Exam-1/Exam-code2.jpg)

![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Python_Exam-1/Exam-code1.jpg)

### Video for Q2 - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a7305954-3015-409d-810
9-abf000f5515e

# Question 3

### Dataset
[Click here](https://umkc.app.box.com/s/de9bdscv3ys9ff1sjogbfzppzy1o477a) to download dataset. 

The data file is a CSV titled 'Weather' which contains 96453 rows of data and includes the following columns: 

**'Formatted Date':** a date column which contains date and time in the format yyyy-mm-dd hh:mm:ss.ms +0000

**'Summary':** summary of the cloudiness

**'Precip Type':** rain or no rain

**'Temperature (C)':** float value

**'Apparent Temperature (C)':** float value

**'Humidity':** float value

**'Wind Speed (km/h)':** float value

**'Wind Bearing (degrees)':** float value

**'Visibility (km)':** float value

**'Loud Cover':** float value

**'Pressure (millibars)':** float value

**'Daily Summary':** string that contains a short summary for weather

### Data analysis and model prediction
Source code can be found [here](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/Project_Exam_1/ProjectExam1_Question3.ipynb)


![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_1.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_2.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_3.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_4.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_5.PNG)

![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_6.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_7.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_8.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_9.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_10.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_11.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_12.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_13.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_14.PNG)

## Creating scatter plots for the data
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_15.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_16.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_17.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_18.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_19.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_20.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_21.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_23.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_24.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_25.PNG)

### Video Link for Q4 - https://drive.google.com/file/d/1bdgrsVGONYgja2ItvOTdN2zODVcSxjkt/view?usp=sharing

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
| **MultinomialNB** | 0.9757847533632287 | 0.968609865470852 | 
| **Linear SVM** | 0.9820627802690582 | 0.9802690582959641 | 
| **Poly SVM** | 0.9408071748878923 | 0.9399103139013453 |
| **Sigmoid SVM** | 0.9802690582959641 | 0.97847533632287 |
### Observations - For this particular data set
* CountVectorizer performed better across all the models than TFIDFVectorizer
* SVM performed better than Multinomial Naive Bayes
* Linear SVM performed best

### Video Link for Q4 - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=c5d8a045-7af1-462b-a01a-abf0010361f4

# Q5
Pick any dataset online for the classification problem which includes both numeric and non-numeric features.

a. Perform exploratory data analysis on the data set (it can be anything on your choice that gives insight about the dataset)

b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better results.

c. Try SVM with linear and non-linear kernels and report which one gives better performance.

## Task a:
### About dataset

This dataset is about past loans. The Loan_train.csv data set includes details of 346 customers whose loans are already paid off or defaulted.
 
It includes following fields:
* Field : Description
* Loan_status : Whether a loan is paid off on in collection (Categorical)
* Principal : Basic principal loan amount at the (Numeric)
* Terms : Origination terms which can be weekly (7 days), biweekly, and monthly payoff schedule (Categorical)
* Effective_date : When the loan got originated and took effects (Date: Non-Numeric)
* Due_date : Since it’s one-time payoff schedule, each loan has one single due date (Date: Non-Numeric)
* Age : Age of applicant (Numeric)
* Education : Education of applicant (Categorical)
* Gender : The gender of applicant (Categorical)

### Exploratory Data Analysis (EDA)
Let’s see how many of each class is in our data set
### Principal
![principal](https://user-images.githubusercontent.com/1732922/86618187-7b194d00-bf86-11ea-85ad-3a97222f229c.png)
### Age
![age](https://user-images.githubusercontent.com/1732922/86618189-7c4a7a00-bf86-11ea-857f-8fbb7499f4fa.png)

86 % of females pay their loans while only 73 % of males pay their loans.
### Day of week
![dayofweek](https://user-images.githubusercontent.com/1732922/86618192-7ce31080-bf86-11ea-9b8b-5f84fce6854c.png)


We see that people who get the loan at the end of the week don't pay it off, so lets use Feature binarization to set a threshold value less then day 4.

For the non-numeric columns, we applied **binarization** and **one-hot encoding** to convert to numeric columns.

After **feature selection** and **normalizing** the data, we fit the models.

### Classification
## 1. NAIVE BAYES (NB)
Naive Bayes classifies objects based on Bayes' Theorem with an assumption that the predictors (features) are independent of each other.<br>Bayes theorem is a way to calculate posterior probability P(c|x) from the P(c), P(x), P(x|c).<br>Naive Bayes is naive because it assumes the presence of a particular feature is completely unrelated to the presence of another, and each of them contribute to the posterior probability independently.<br>Therefore the posterior probability could be expressed as follows:

![Bayes' Theorem](https://anniepyim.github.io/kaggle_images/Bayes_rule.png)

[Bayes' Theorem](https://www.analyticsvidhya.com/blog/2017/09/naive-bayes-explained/)<br>

We could use Naive Bayes to calculate the probability of some class c given the condition x.

**Step 1**: We convert the data to a frequency table.<br>

**Step 2**: We calculate the probability of each outcome P(c), each weather condition P(x), and the likelihood P(x|c)<br>

**Step 3**: We can then plug in the numbers into the NB equation above to calculate the probability of each outcome (class) given some weather condition P(c|x). Assign the object to the class with the highest probability<br>

It's called **Gaussian NB** because it assumes the distribution of likelihood of features P(x|c) to be **Gaussian** (normal).<br>

**Pros**:
* Fast and relatively high accuracy in multiclass problem<br>
* Performs well with less training data (when the assumption of independence hold, and the input features are categorical)<br>

**Cons**:
* Assumption of independent predictors, which is almost impossible in real life situation<br>
* Assumption of normally distributed input features, if it's continuous<br>
* If the categorical variable has a category in the test data but not in the train data, the probability of this cat will be assigned zero and prediction is not possible

## 2. K-NEAREST NEIGHBOUR (kNN)
kNN classified an object by a majority vote of the object's neighbours, in the space of input parameters. The object is assigned to the class which is most common among its k (an integer specified by human) nearest neighbour. It is a non-parametric, lazy algorithm. It's non-parametric since it does not make any assumption on data distribution (the data does not have to be normally distributed). It is lazy since it does not really learn any model and make generalization of the data (It does not train some parameters of some function where input X gives output y).<br>

![kNN](https://anniepyim.github.io/kaggle_images/kNN.png)

## 3. Support Vector Machine
Support Vector Machine (SVM) constructs a hyperplane (or a set of hyperplanes in higher dimensional space) in the feature space, that could separate objects into classes. A good hyperplane is the one that has the largest distance to the nearest training data-point of any class. Those nearest training data points are called Support Vectors.

![SVM](https://anniepyim.github.io/kaggle_images/SVM_1.png)

* H1 is not a good hyperplane as it doesn't separate the classes
* H2 does but only with small margin
* H3 separates them with maximum margin (distance)

### Parameters of SVM
There are three main parameters which we could play with when constructing a SVM classifier:

* Type of kernel
* Gamma value
* C value

### Report
The accuracy of the built model using different evaluation metrics:

|Algorithm | Jaccard |	F1-score	|
|------|------|------|
|Naive Bayes	|0.67	|0.69	|
|kNN	|0.79	|0.78	|
|Linear SVM	|0.74	|0.63	|
|Non-Linear SVM|0.80	|0.76	|

Video: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6078d088-5360-4099-a2d8-abf00111ba4b
