Python is an interpreted, object-oriented, high-level programming language.
# Hello World
```python
print("Hello Python World!")
```
### Shortcut Keys for Jupyter Notebook.
* A -> Create a cell above it
* B -> Create a cell below it
* Shift+Enter -> to run a cell

# Variable and Types
### **Number**: int (1), float or Decimal (1.0), complex Number (2j).
```python
20/4 # float
int + float =float

int('100') #100 string to int
int('100',2) # 4 string to base 2

#casting
int(20/4) # int is a built-in class that breaks capitalization rules

# round function
round(14/3) # 3
round(14/3,2) # 4.67 round till 2 decimal point

# Problem with float: float uses approximation, which might cause decimal issues
1.2-1.0 #0.199999999999999.....
# solution 1
round(1.2-1.0) # 2
```
##### Use Decimal module
```python
from decimal import Decimal,getcontext
Decimal(1.2) # Decimal('1.1999999999999999555910790149937383830547332763671875') 
# 1.2 !=1.2 that why we are getting the above case
# a variable class that can be used to represent a correctly rounded decimal number in Python
```
### **Strings** : '1' , '1'+'1'='11' # string concatenation
```python
name='My name is Mohit Negi'
name[0] # 'M'

# Slicing
name[0:7:1] #'My name' 
# 0 -6 [7(exclusive)]

# REVERSE STRING
name[len(name)::-1] # 'igeN tihoM si eman yM'
```

### **booleans** : True, False
```python
bool(1) #True
bool(0) # False
bool(-1) # True

bool('True') # True
bool('False') # True
bool('') # False empty string is False otherwise True

bool({}) # False
bool([]) # False
```

```python
x=1
# type function returns the type of the variable
type(x) -> int
```
# Data Structures
### List : []
* list is like a dynamic array, used to store homogeneous or heterogeneous values.
```python
my_list=[1,2,3,4]
my_list=['list', 'of', 'string']
my_list=[1,'list',False,[]]

# returns length of list
len(my_list) 
```
##### Append
```python
  my_list.append(value/list)
```

### Sets : {}
* represents a set of elements. [order is not guaranteed]
* removed repeated elements.
```python
my_set={1,1,2,3,4,5}
print(my_set) -> {1,2,3,4,5}
```

### Tuples : ()
* fixed values [modification not possible]
```python
my_tuple = (1,2,3)
```

### Dictionaries : {key:value}
* Key-value pairs [unique key : int, float, string]
```python
my_dictionary={
     'apple':'A red apple'
     'bear':'A scary animal'
}
```

# Operator

### Arithmetic operator
```python
 
   # add / sub
   1+1 -> 2
   1-1 -> 0

   #  Multiply
   4*5 -> 20
   5**2 -> 5^2 -> 25
   
   # Divide /modulus
     20/5 -> 4.0(float or decimal value)
     20//5 -> 4 (int)
     19%5 -> 4 (remainder)(int)
  
   # String
     'Mohit'+' Negi' -> 'Mohit Negi'
     'M_'*4 -> repeat M_ 4 times ->'M_M_M_M_'
```

### Comparision:
```python
==, <,<=,>,>=
```
### Logical
```python
AND, OR, NOT
```
### Membership
```python
1 in [1,2,3,4,5,6]  #True
10 in [1,2,3,4,5,6] #False

'cat' in 'my pet cat' #True
'cat' in 'catiiiiiii' #True : as catiiii contains cat
```

# Control Flow
### if_elif_else
```python
   if condition:
   elif condition:
   else: 
```
**EXAMPLE**
```python
# write a program that prints 
# 'FizzBuzz' if num divisible by 15
# 'Fizz' if num divisible by 3
# 'Buzz' if num divisible by 5 else print number

for number in range(1,101):
    if number % 15 ==0:
        print("FizzBuzz")
    elif number % 3 ==0:
        print("Fizz")
    elif number % 5==0:
        print("Buzz")
    else:
        print(number)

#### LIST COMPREHENSION VERSION
['FizzBuzz' if number % 15 ==0 else "Fizz" if number % 3 ==0 else "Buzz" if number % 5==0 else number for number in range(0,101)]

```

## loop
* While and for loop
### While
```python
from datetime import datetime
wait_until= (datetime.now().second+2)%60
while datetime.now().second !=wait_until:
    pass #used for empty code body
print(f'we are at {wait_until} seconds!')
```
* Break: used to break from closest loop.
* Continue: Skip the content next to it.

**Break-else**
```python
n=11
i=0
while i<n:
    if i==10:
        print("break skip else")
        break;
    i+=1
else:
    print("break statement didn't execute")

Output:
if n==10 -> break statement didn't execute.
if n==11 -> break skip else
```
### For loop
```python
for i in range(0,10):
    print(i)
```
* Break: used to break from the closest loop.
* Continue: Skip the content next to it.

**Break-else**
```python
n=11
for i in range(0,n):
    if i==10:
        print("break skip else")
        break;
    i+=1
else:
    print("break statement didn't execute")

Output:
if n==10 -> break statement didn't execute.
if n==11 -> break skip else
```

# Function in python
```python
def multiply_by_three(n):
    return n*3
```
* return type NoneType, tuple(more than one value), single value

## Postional parameter & Named Parameter
```python
def add_numbers(a,b,c=1):
    return a+b+c

add_numbers(1,2,c=3)
# positional parameter (a,b), Named parameter (c [default value 1])
```
## *args [Positional argument] , **kwargs[Keyword argument]
```python
import math
def operation(*args,**kwargs):
    if kwargs.get('operation')=='add':
        print(sum(args))
    elif kwargs.get('operation')=='multiply':
        print(math.prod(args))
    else:
        print("send : operation=\'add\' or operation=\'multiply\'")
```
```python
operation(1,2,3,4,5,operation="multiply")
```

## Inner function:
```python
# a*b+c
def multiply_and_add(a,b,c):
    def multiply(a,b):
        return a*b
    return multiply(a,b)+c
```
```python
multiply_and_add(2,3,1)
```
## Lambda function : function w/o name [single line]
```python
(lambda x: x+3)(5)
```
```cmd
output: 8
```
## Decorators: use to modify the behavior of Function
```python
def multiply_factor(func):
    def wrapper(a,b):
        x=func(a,b)
        x=x**0.5
        return x
    return wrapper

@multiply_factor
def add_two_number(a,b):
    return a+b
```
```python
add_two_number(21,4)
# add_two_number= multiply_factor(add_two_number)
# output : 5.0
```
# Data Structure in detail

## LIST :[]
```python
my_list=[1,2,3,4,5]
# list_var[start:end:jumps]  start to end -1

my_list[0:6:2] # [1,3,5]
my_list[6:0:-1] # [5,4,3,2,1]

# Using range to create list.
my_list=list(range(101))

# Insertion
my_list.append(5) # add at the end of list
my_list.insert(3, 'a new value') # add at location 3

# Deletion
my_list.remove('a new value')
my_list.pop()

# Reference
a=[1,2,3,4,5] 
b=a # reference to same memory location
a.append(6)
print(a)  # [1,2,3,4,5,6]

# Copy
c=a.copy() # pointing to new copy
a.append(7)
print(c) #[1,2,3,4,5,6]
```

## Tuple and set
```python
# set
my_set={1,2,3}

# add element
my_set.add(4) # {1, 2, 3, 4}

# delete element
my_set.discard(2) # {1, 3, 4}
```

## List and dictionary
```python
animals={'a':'aadvark',
         'b':'bear',
         'c':'cat'
}

# add
animals['d']='dog'

# keys and values
print(animals.keys()) #dict_keys(['a', 'b', 'c', 'd'])
print(animals.values()) #dict_values(['aadvark', 'bear', 'cat', 'dog'])

# error
# animal['e'] key not found
# safe way use get('e')
if animals.get('e')==None: # safe way to access value from dict
    print("key not found")
else:
    animal.get('e')
```

```python
# LIST and Dictionary
animals={'a':['aadvark'],
         'b':['bear'],
         'c':['cat']
}

# animals['d'].append("dog") KeyError
# solution 1:
if 'd' not in animals:
    animals['d']=[]
animals['d']=['dog']

# items()
list(animals.items()) # [('a', ['aadvark']), ('b', ['bear']), ('c', ['cat']), ('d', ['dog'])]

# Solution 2 : use Default Dictionary
from collections import defaultdict
animals= defaultdict(list)
print(animals)             # defaultdict(<class 'list'>, {})
animals['d'].append('dog')
print(animals) # defaultdict(<class 'list'>, {'d': ['dog']})

# default []
animals['e'] # []
```

# List Comprehensions :
### List comprehension offers a shorter syntax when you want to create a new list based on the values of an existing list.
```python
#list
my_list=[1,2,3,4,5]
# 2* item
[2*item for item in range(0,11)] # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

# filter
[2* item for item in range(0,11) if item%2==0] # [0, 4, 8, 12, 16, 20]
```
#### with function
```python
# with function
my_string="My name is xyz. I live in y place."

def clean_word(word):
    return word.replace('.',"").lower()

[clean_word(word) for word in my_string.split()] # ['my', 'name', 'is', 'xyz', 'i', 'live', 'in', 'y', 'place']
```
#### Nested list comprehension
```python
# Nested list comprehension
[[word for word in sentence.split()] for sentence in my_string.split(".") if sentence!=""]
# [['My', 'name', 'is', 'xyz'], ['I', 'live', 'in', 'y', 'place']]
```

# Dictionary Comprehension
### Dictionary comprehension offers a shorter syntax when you want to create a new Dictionary based on the values of an existing list/dictionary.

```python
animals={'a':'aadvark',
         'b':'bear',
         'c':'cat'
}
animals.items()
# dict_items([('a', 'aadvark'), ('b', 'bear'), ('c', 'cat')])
```

```python
{item[0]:item[1] for item in animals.items()}
#{'a': 'aadvark', 'b': 'bear', 'c': 'cat'}
```
### or
```python
{key:value for key,value in animals.items()}
#{'a': 'aadvark', 'b': 'bear', 'c': 'cat'}
```

# Class
```python
class Student:
    school="Aps" # static variable : can be called using class name
    def __init__(self,name,e_number):
        print("~~~~ CONSTRUCTOR ~~~~~")
        self.name=name # instance attribute: accessed outside
        self.e_number=e_number # instance attribute: accessed outside
        self._fees=123 # protected
        self.__due=0   # private
    
    def static_function(): # no self
        return Student.school
    
    def __del__(self): 
        print("xxxxx lamao dead :xxxx")
    
    
     def print_details(self): # instance Method
        print(f'student_name : {self.name}, Rollno:{self.e_number}, School_name:{Student.static_function()}')
```
```python
def function():
    mohit=Student("mohit",123)
    mohit.print_details()

function()
# ~~~~ CONSTRUCTOR ~~~~~
# student_name : mohit, Rollno:123
# xxxxx lamao dead :xxxx
```
## Inheritance
```python
class Animal:
    def __init__(self):
        print("Animal created")
    def speak(self):
        print("Animal has different voice")

class Dog(Animal): # inheritance
    def __init__(self,name):
        super().__init__() # calling parent init
        self.name=name
    
    def speak(self):
        super().speak() # parent speak
        print("woof woof")
```
```python
coco=Dog("coco")
coco.speak()

#Animal created
#Animal has different voice
#woof woof

```

# Exception try/except/finally
* used to handle exceptions
```python
try:
    1/0
except Exception as e:
    print("can't divide by 0")
finally:
    print("release resources")
```

## using decorator
```python
def handle_exception(func):
    def wrapper(a,b):
        try:
            return func(a,b)
        except TypeError:
            print("There was a type error")
        except ZeroDivisionError:
            print("can't divide by zero")
        except Exception:
            print("unknown error")
    return wrapper

@handle_exception
def divide_fn(a,b):
    return a/b
```
```python
divide_fn(1,2) # 0.5
```
```python
divide_fn(1,0) # can't divide by zero
```
## Raising Error
```python
@handle_exception
def divide_fn(a,b):
    raise Exception()
    return 
```
```python
@handle_exception
def divide_fn(a,b):
    raise ZeroDivisionError()
    return 
```

## Custom Exception
```python
class CustomException(Exception):
    pass

def causeError():
    raise CustomException("custom error")
``
```python
causeError()
```
```python
---------------------------------------------------------------------------
CustomException                           Traceback (most recent call last)
Cell In[206], line 1
----> 1 causeError()

Cell In[205], line 5, in causeError()
      4 def causeError():
----> 5     raise CustomException("custom error")

CustomException: custom error
```

# Thread And Process
[process]-[contains thread]
## Thread
```python
import threading
import time

def long_square(n):
    time.sleep(1)
    results[n]=n**2
results={} # Thread share memory, the result can be updated on the dictionary.
thread_list=[threading.Thread(target=long_square,args=(n,)) for n in range(0,10)]

[t.start() for t in thread_list] # TO start thread

[t.join() for t in thread_list]   # hold the program till all thread get executed
print(results) 

# {0: 0, 1: 1, 2: 4, 3: 9, 4: 16, 5: 25, 7: 49, 6: 36, 8: 64, 9: 81}
```
## Process
```python
from multiprocess import Process

def long_square(n):
    time.sleep(1)
    results[n]=n**2
results={}

process_list=[Process(target=long_square,args=(n,)) for n in range(0,100)]
[p.start() for p in process_list]

[p.join() for p in process_list]  
print(results)
# {}
# here we have to use file or ipc to update result
```

# Working with files
### Read
```python
file=open('data.txt',"r")
file.readline()
```
### write
```python
file=open('data.txt',"w")
file.write("line1\n")
file.write("line2\n")
file.write("line3\n")
file.write("line4\n")
file.close()

line1
line2
line3
line4
```
### Append
```python
file=open('data.txt',"a")
file.write("line1\n")
file.write("line2\n")
file.write("line3\n")
file.write("line4\n")
file.close()

line1
line2
line3
line4
line1
line2
line3
line4
```
# with open
```python
with open("data.txt",'a') as f:
    f.write("something")
    f.write(" else")


line1
line2
line3
line4
line1
line2
line3
line4
something else
```
# ArgParser : pass arguement from command line
```python
from argparse import ArgumentParser


parser=ArgumentParser()
parser.add_argument("--output",'-o',required=True, help='destination_file')
parser.add_argument("--text",'-t',required=True, help='text to be written')

args=parser.parse_args()
with open(args.output,'a') as f:
    f.write(args.text)
```
```cmd
>> python .\main-program.py -o output.txt -t "hello world!"
hello world!
```
# Packages and Module

* Module is a file.py
* Package is a collection Modules and also contain <code>__init__.py</code> file

```python
├───utility
|   |____ __init__.py
|   |____ calculate.py
└─── main-program.py
|___ add_module.py
```

## add_module.py : Module
```python
def add(a,b):
    return a+b

print(f'name is {__name__}')


if __name__=='__main__': # only used as import 
    print('This is a module, use using \n*import add_module*')
```
## utility : Package
### <code>__init__.py</code>
```python
print(f'name is {__name__}')
```
## caculate.py
```python
def square_root(n):
    return n**0.5

print(f'name is {__name__}')
```
## main-program.py
```python
from add_module import add
from utility.calculate import square_root

print("hello world")
print(f'add 1 and 2 :{add(1,2)}')
print(f'sqr root 25 :{square_root(25)}')

print(f'name is {__name__}')
```
```cmd
output:
name is add_module
name is utility
name is utility.calculate
hello world
add 1 and 2 :3
sqr root 25 :5.0
```
















