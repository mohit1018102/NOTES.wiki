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
* Key-value pairs
```python
my_dictionary={
     'apple':'A red apple'
     'bear':'A scary animal'
}
```




