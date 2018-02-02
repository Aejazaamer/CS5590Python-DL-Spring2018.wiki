Welcome to the CS5590Python-DL-Fall2017 wiki!

***
# **Author**

By Mohammed Khaja Aejazuddin Aamer

# **Objective**

This Lab Assignment is about basics of python programming. There are four tasks in this Assignment.
* Task 1 is to use the concept of loops for UMKC web Application login. 
* Task 2 is to use functions to find the Middle word, Longest word in a sentence and reverse that sentence.
* Task 3 is to find triplets from a given list.
* Task 4 is to find common and not common items for two different lists.

# **Features**
* A range of basic datatypes are available: Numbers, Strings, lists.
* Code can be grouped  into modules and packages.
* Datatypes are dynamic meaning errors are caught very fast.

# **Configuration**
* Python 3.6


# Input/Output(Screenshot)
![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%201/Documentation/task1a.PNG)
### Task 1 
Here user is prompted for the right password until all the requirements are met.

***

![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%201/Documentation/Task%202a.png)
### Task 2
Here we find the middle word, longest word and the reverse of the sentence of user input.

***

![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%201/Documentation/task3a.png)
### Task 3
Here we find the triplets of given set of numbers.

***

 ![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%201/Documentation/task4a.png)
### Task 4
Few names of students are already given input in the program and with the help of lists we are finding students taking both course and students not common in both the courses.




***

# Implementation
## 1.   Code for UMKC web application login
With the help of loops we are creating a set of conditions to be met for a UMKC web login.
![](https://github.com/Aejazaamer/CS5590Python-DL-Spring2018/blob/master/Lab%20Assignment%201/Documentation/task1b.png)


***




## 2. Code to find the middle word, longest word and reverse the sentence.




## 3. Code to find triplets from a given list.

`def find_triplets(m, n):            
    value = True`
    
`for i in range(0, n - 2):`     

        for j in range(i + 1, n - 1):   #iterating j in i

            for k in range(j + 1, n):   #iterating k in j

                if (arr[i] + arr[j] + arr[k] == 0):     #arr is array of all values of i
                    print(arr[i], arr[j], arr[k])`

`number = input('enter your list:')
arr = list(map(int, number.split()))
n = len(arr)
find_triplets(arr, n)`


# Deployment

# Limitation


# References


