# Author

By Mohammed Khaja Aejazuddin Aamer

# Objectives

Four Tasks are to performed and they are.

* Applying linear Analysis from the selected data set which consists of two class.
* Working on SVM on the data set from sci kit-learn using two different kernels.
* Extracting summarized data from a random text.
* share views on changes in value of k and how it affects accuracy.

# Features
* nltk for classifying text.
* feature selection models in sci-kit learn.

# Configuration
* Python 3.6 with numpy package
* Sci-kit learn
* nltk package 

# Input/Output(Screenshots)
## Task 1

![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%203/Documentation/1.png)
 
## Task 2

![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%203/Documentation/2.png)

## Task 3

![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%203/Documentation/3.png)


# Implementation
## Task 1
* LDA analysis makes discriminant function in order to maximize difference between groups of function whereas Logistic regression works like normal least square regression.
* LDA is used mostly for categorization and logistic regression is used where odd ratios for variable are needed.

![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%203/Documentation/task1.png)

## Task 2
* rbf kernel is best for the data set chosen.
* linear kernel works best for data set is linearly separable and and RBF(Radial Function Kernel) for non- linear problems.
* Our data set is non-linear hence RBF gives more accuracy for us.
 

![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%203/Documentation/task2.png)

## Task 3
* Applying lemmatization on the text and selected top 5 words and then adding all the sentences with the top five repeated words. 

![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%203/Documentation/task3.png)

## Task 4
* We can think k as controlling shape of decision boundary.
* when k = 1(small) we are making the region of prediction small and forcing our classifier to be blind. A small k provides more flexible fit which will have low bias and more variance.
* when k = 50 will have smoother decision boundaries.
* increasing k will decrease accuracy whereas reducing k will have more accuracy as we are testing on exact same data.


# Deployment
* The codes are written and executed in Pycharm. The codes are placed in source folder and the Output screenshots are kept in Documentation folder and uploaded in the GitHub.

# Limitation
*The nltk.Text docstring warns that it's more of a demonstration tool than an analysis tool

# References
* https://stackoverflow.com
* https://www.python.org
