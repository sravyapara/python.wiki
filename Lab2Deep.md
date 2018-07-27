                                  Deep Learning Lab 2 Assignment

Team Members:

Vineeth Reddy Kottam(18)

Sravya Para(23)

Madhukar Reddy(37)

Introduction:

In this lab we are performing text and image classification on CNN and RNN Models.

Objective:

Applying Text classification and Image classification for CNN Model. Applying Text classification for RNN Model and comparing Text classification for both CNN and RNN Model using a different data set that is not used in the class

Approach:

By changing some of the hyper parameters and comparing which model is best for text classification among CNN and RNN Model.

Workflow:

Question 1:

Text classification of CNN Model with a different test data. Change the hyper parameters and note down the accuracy. Here I'm observing the changes with respect to learning rate in the below cases. I observed that as the learning rate is decreasing Accuracy is increasing and loss is decreasing.

Case 1:

Optimizer: AdamOptimizer Learning Rate: 0.01 No of steps: 400
Loss: 9.03589 Accuracy: 0.666667

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q1.1.PNG)

Case 2:

Optimizer: AdamOptimizer Learning Rate: 0.001 No of steps: 400
Loss: 3.95818, Accuracy: 0.333333 

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q1.2.PNG)

Case 3:

Optimizer: AdamOptimizer Learning Rate: 0.0001 No of steps: 400
Loss: 0.205719, Accuracy: 1 

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q1.3.PNG)

Tensor Flow:

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q1%20Tensor%201.PNG)

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q1%20Tensor%202.PNG)

Question 2

Text classification of RNN Model with a different test data. Change the hyper parameters and note down the accuracy. Here I'm observing the changes with respect to learning rate in the below cases. I observed that as the learning rate is decreasing Accuracy is increasing and loss is decreasing.

Case 1:

 Optimizer: AdamOptimizer learning_rate = 0.01 training_iters = 2000
Average Loss= 7.419359, Average Accuracy= 1.00%

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q2.1.PNG)

Case 2:
 
Optimizer: AdamOptimizer learning_rate = 0.001 training_iters = 2000
Average Loss= 1.048142, Average Accuracy= 65.00%

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q2.2.PNG)

Case 3:
 
Optimizer: AdamOptimizer learning_rate = 0.0001 training_iters = 2000
Average Loss= 2.540796, Average Accuracy= 32.00%

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q2.3.PNG)

Question 3:

As comparing the results in Question 1 and Question 2, I Found that CNN Model is the best model to implement text classification because for the same learning rates, same Optimizer's and same data we observed that loss is less in CNN Model and Accuracy is more in the CNN Model.

Question 4:

Used Image data from the link  https://www.kaggle.com/slothkong/10-monkey-species to implement image classification in CNN Model.

Case 1:

Filter size 16,36 final layer = 128 No of Steps: 500
Test accuracy 0.131

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q4.1.PNG)

Case 2:

Filter size 32,64 final layer = 128 No of Steps: 500
Test accuracy 0.1845

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q4.2.PNG)

Case 3:
Filter size 64,128 final layer = 128 No of Steps: 500
Test accuracy 0.3878

![](https://github.com/sravyapara/python/blob/master/Lab2Deep/Documentation/Q4.3.PNG)










