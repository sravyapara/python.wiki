Team 17 Lab Assignment 1

Member 1: Vineeth Reddy Kottam, class id : 18

Member 2: Sravya Para, class id: 23

Video link : https://youtu.be/LLvCz48ZD1Q

## Question 1:
Validating password against database rules:

	Initilazing the symbol list with the special characters to validate later in the code.
	Checking for password length if it is less than 6 or greater than 16 using len operator

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/pwd1.png)

	Checking if there is any number in the password using isdigit()
	Checking for upper case and lower case alphabets using isupper() and islower()

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/pwd2.png)

	Checking for special characters from the list declared.
	If the given password matches all the conditions then the result is displayed as password is correct

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/pwd3.png)

Output:
The password is correct only if it matches all the conditions

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/pwdop.png)


## Question 2

Python function that accepts a sentence from user and displays the Middle word, Longest word, reversed word

For printing the middle word we made use of the middle word by counting the number of words in that sentence using split and len() functions.

After getting the length of words,  if even then the middle 2 words are printed and if odd the middle word is printed


![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/midword1.png)

 For printing the longest word, initially the first word in the sentence is taken as longest word as the longest is initialized to 0, then the next word is compared with the first word and if it is longer the longest_word is replaced to 2nd word and the loop continues till all the words are checked	

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/longest.png)

For printing the reversed sentence:
As we are using split function and using the below logic for reversing , the statement gets reversed

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/reverse.png)

Output:

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/q2op.png)

## Question 3:

For printing the triplets, we defined a functions with 2 arguments A, arr_size. A is the list of numbers and arr_size is the length.
I,j,k are fixed as the 1st 3 values in the below for loop and are checked if the sum is zero if the sum is zero then the triplets are printed else the loop continues to search another triplet


![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/q3.png)

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/q3_2.png)

Output:

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/q3op.png)

## Question 4:

Displaying the list of students who are common in both web and python:

	First we created two lists f and sas web and python student lists and assigned students 
	We then created two empty lists, common_elements and uncommon_elements.
	We compared the names from web to python and if there is a match the name is appended to common_elements list 
	The symmetric difference elements are appended to uncommon_elements


![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/question4.PNG)

output:

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/q4opp.png)

## Question 5:

program to create any one of the following management systems
for this question we created an airline booking system
First a class person is defined  and parameters are passed, also we made use of __init__ constructiors as per the requirement

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/q5_3.png)

**Inheritance and usage of super class:**
We used inheritance from the class person to the class passenger and used the super class constructor
We also made use of self in the code
We created classes person, passenger, employee ,flight 

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/Inheritance.png)

**Multiple Inheritance:**

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/Multiple%20Inheritance.png)

**Private class:**
Used a private data member in Flight class to not to disclose the flight details.

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/Private%20class.png)

Output:

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/q5op.png)

## Question 6:

We used numpy to create a random variable of size 15 using random.randint
To get the most frequent item in the list we used argmax function 


![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/q6.png)

output:

![](https://github.com/sravyapara/python/blob/master/lab1/Documentation/q6op.png)





