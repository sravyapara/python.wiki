## Team 17: Lab Assignment 2

Name: Sravya Para. class id:23

Name: Vineeth reddy Kottam, class id:18

youtube link : https://youtu.be/ahXcI28dU0k

Objective:
In this assignment we have learnt using the machine learning algorithms using in built packages :sklearn, numpy, nltk

## Question 1:

Using linear and logistic regression.

we have taken Iris data set and trained the two models and predicted the accuracy rate on test data

![](https://github.com/sravyapara/python/blob/master/lab2/documentation/LinearDiscriminantAnalysysq1.PNG)

output:

![](https://github.com/sravyapara/python/blob/master/lab2/documentation/LinearDiscrimantAnalysisq1Output.PNG)

 LDA and logistic regression:

Logistic regression estimates the probability very fast and also without conditions. LDA estimates with marginal and conditional estimates.

When the same data is applied on both the models, LDA provides more accuracy than linear regression as linear regression performs on more values

## Question 2:

We used Iris data sets, we split the data into 20% testing and the rest to training data.

We applied svc with Linear kernel  and RBF Kernel.


![](https://github.com/sravyapara/python/blob/master/lab2/documentation/q2code.PNG)

output:

![](https://github.com/sravyapara/python/blob/master/lab2/documentation/q2op.PNG)

linear kernel is better than RBF kernel as the accuracy for RBF is less than linear and the accuracy score is dependent on the Random state numerical.

## Question 3:

The input sentence is taken from a file and the lemmatizing, stemming, tokenization, count are performed using the imported libraries

![](https://github.com/sravyapara/python/blob/master/lab2/documentation/NLTKQ2.PNG)

output:

![](https://github.com/sravyapara/python/blob/master/lab2/documentation/NLTKOutputQ2.PNG)

## Question 4

KNN is a supervised Non Parametric learning. K will control the shape of decision boundary

we have used iris dataset and applied the knn method to the training data and predicted accuracy on test data

![](https://github.com/sravyapara/python/blob/master/lab2/documentation/knncode.PNG)

A small value for K gives the most flexible fit, it has low bias and high variance.

Output when k=1

![](https://github.com/sravyapara/python/blob/master/lab2/documentation/k1op.PNG)

Output when k=50

Large values of K has more bias and low variance and it has smoother decision boundaries


![](https://github.com/sravyapara/python/blob/master/lab2/documentation/k50op.PNG)



