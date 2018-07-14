Team Members:
1.	Vineeth Reddy Kottam(18)
2.	Sravya Para(23)
3.	Madhukar Reddy(37)


OBJECTIVE:
Applying Logistic Regression with a data set which is not used previously by changing the hyper parameter and also plot tensor flow graph.

Approach:

Used load_breast_cancer dataset in this question from Scikit library to calculate loss and accuracy.

Question 1

Dataset Used:

We used load_breast_cancer dataset provided by scikit library which should have a total samples of 569 and dimension as 30.

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/Dataset1.png)

Code Snippet:

Loaded the load_breast_cancer and setting the data and target.

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/CS1.PNG)

Reshaping the dataset data and assigning the placeholders

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/CS2.PNG)

Assigning weights and base to fine logistic regression. Used sigmoid function to fine the logistic regression. And on using sigmoid cross entropy with logits we are finding loss. Optimizing the loss using different optimizers for minimizing the loss.

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/CS3.PNG)

Giving number of steps and finding accuracy.

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/CS4.PNG)

Hyper parameter:

Changing Optimizers

1. Learning rate = 0.0001, No of steps = 400, Optimizer = AdagradOptimizer

Loss is 0.615
Accuracy is 56.56
2. Learning rate = 0.0001, No of steps = 400, Optimizer=GradientDescentOptimizer
 Loss is 0.5294
Accuracy is 82.3
3. Learning rate = 0.0001, No of steps = 400, Optimizer = AdamOptimizer
   Loss is 0.5374
Accuracy is 79.7
4.  Learning rate = 0.0001, No of steps = 400, Optimizer = RMSPropOptimizer
Loss is 0.518
Accuracy is 85.2
Changing Learning Rate:
1. Learning rate = 0.001, No of steps = 400, Optimizer = AdagradOptimizer

Loss is 0.535
Accuracy is 79.9
2. Learning rate = 0.01, No of steps = 400, Optimizer = AdagradOptimizer
Loss is 0.522
Accuracy is 85.1
3.   Learning rate = 0.1, No of steps = 400, Optimizer = AdagradOptimizer
 Loss is 0.69
Accuracy is 37.8


Tensor flow:
 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/TensorflowQ1.PNG)
Best Result:
On using AdagradOptimizer we get less loss and better accuracy for a learning rate of 0.01.
 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/BestAccQ1.PNG)

Objective:

Applying Word embedding’s with a data set which is not used previously by changing the hyper parameter and also plot tensor flow graph.

Approach:

Used a sample data and changed all the hyper parameters like learning rate, Optimizers and Number of steps.
 
Code Snippet:

Giving vocabulary size as 2000 so that graph is clear

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/CS5.PNG)

Assigning all the parameters 
 
 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/CS6.PNG)

Setting Input Data

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/CS8.PNG)

Calculating Loss function

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/CS9.PNG)

Plotting the data 

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/CS10.PNG)

Question 2

Used some random text stored in a text file.

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/DataQ2.PNG)

Hyper parameters

Changing Optimizers

1. Learning rate = 0.0001, No of steps = 20, Optimizer = AdagradOptimizer

Loss is 0.321

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/OPT1.png)

2. Learning rate = 0.0001, No of steps = 20, Optimizer=GradientDescentOptimizer
 Loss is 0.306

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/OPT2.png)

3. Learning rate = 0.0001, No of steps = 20, Optimizer = AdamOptimizer
   Loss is 0.302

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/OPT3.png)

4.  Learning rate = 0.0001, No of steps = 20, Optimizer = RMSPropOptimizer
Loss is 0.338

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/OPT4.png)

Changing Learning Rate:
1. Learning rate = 0.001, No of steps = 20, Optimizer = AdagradOptimizer

Loss is 0.318
2. Learning rate = 0.01, No of steps = 20, Optimizer = AdagradOptimizer
Loss is 0.336
3.   Learning rate = 0.1, No of steps = 20, Optimizer = AdagradOptimizer
 Loss is 0.28

Changing No of steps:
1. Learning rate = 0.001, No of steps = 20, Optimizer = AdagradOptimizer

Loss is 0.318

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/N1.png)

2. Learning rate = 0.001, No of steps = 100, Optimizer = AdagradOptimizer

Loss is 0.34

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/N2.png)

3. Learning rate = 0.001, No of steps = 200, Optimizer = AdagradOptimizer

Loss is 0.306

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/N3.png)

Tensor flow:

 ![](https://github.com/sravyapara/python/blob/master/deeplearning_lab1/documentation/TensorflowQ2.PNG)



