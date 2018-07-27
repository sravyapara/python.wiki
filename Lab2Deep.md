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

Text classification of CNN Model with a different test data. Change the hyper parameters and note down the accuracy.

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

Question 2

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








