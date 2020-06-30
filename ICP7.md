# Objectives
In this lesson, we will review NLP
## Tasks
1. Change the classifier in the given code to
a.  SVM and see how accuracy changes 
b. change the tfidf vectorizer to use bigram and see how the accuracy changes    
`TfidfVectorizer(ngram_range=(1,2))`
c. Set argument `stop_words='english'` and see how accuracy changes
2. Extract the following web URL text using BeautifulSoup `https://en.wikipedia.org/wiki/Google`
3. Save it in input.txt
4. Apply the following on the “input.txt” and show output:
a. Tokenization
b. POS
c. Stemming
d. Lemmatization 
e. Trigram
f. Named Entity Recognition
## Task 1
### Results
|  | Without Stop_Words | With Stop_Words |
| ------------- | ------------- | ------------- |
| **Without SVM and Without Bigrams**  | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/wSwBwSVM.JPG) | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/wBwSVM.JPG) |
| **With SVM and Without Bigrams**  | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/wSwB.JPG) | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/wB.JPG) |
| **Without SVM and With Bigrams**  | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/wSwSVM.JPG) | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/wSVM.JPG) |
| **With SVM and With Bigrams**  | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/wS.JPG) | ![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/e.JPG) |
### Observations
1. Removing stop words from the data always improves the accuracy
2. Using Bigrams alone may not improve the accuracy but classifying with SVM using bigrams improves the accuracy
## Task 2
### Importing libraries to scrape web data and adding to the file
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/nltk1.JPG)
### Adding nltk library and reading the file
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/nltk2.JPG)
### Doing tokenization, POS tagging, Lemmatization and Stemming
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/nltk3.JPG)
### Making Trigrams
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/nltk4.JPG)
### Performing Named Entity Recognition
![](https://github.com/saxena-anshit/Python-DeepLearning-Summer2020/blob/master/Documentation/ICP7/nltk5.JPG)