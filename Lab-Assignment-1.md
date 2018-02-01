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
![hi](https://photos.google.com/photo/AF1QipPhc5EGhAAwiI5yPnMosFN-2LTXccT8J8GxnvJM)

![hello](https://photos.google.com/photo/AF1QipPcVyQVkDQKZ1KCVItMBdtTwzlZWGV490sGaHnN)

[[https://photos.google.com/photo/AF1QipPcVyQVkDQKZ1KCVItMBdtTwzlZWGV490sGaHnN]]

![](https://photos.google.com/photo/AF1QipPcVyQVkDQKZ1KCVItMBdtTwzlZWGV490sGaHnN)

# Implementation
## 1.   Code for UMKC web application login

`import re                                         

print('UMKC Web login\n')

while True:                                        
    inp = input('\nEnter a valid password:')       

    if (len(inp) < 6 or len(inp) > 16):            #checking length of user input
        print('Password should be between 6 and 16 characters.')
    elif re.search('[0-9]', inp) is None:           #searching 0-9 in the user input
        print('Password should have atleast one number')
    elif re.search('[A-Z]', inp) is None:           #searching for upper case characters in user input
        print('Password should have one upper case character')
    elif re.search('[a-z]', inp) is None:           #searching for lower case characters in user input
        print('Password should have one lower case character')
    elif re.search('[$,@,!,*]', inp) is None:       #searching for special characters  in user input
        print('Password should have one special character')
    else:
        print('\nPassword accepted!')
        break `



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


