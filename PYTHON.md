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
1. **Number**: int (1), float or Decimal (1.0), complex Number (2j).
2. **Strings** : '1' , '1'+'1'='11' # string concatenation
3. **booleans** : True, False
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










