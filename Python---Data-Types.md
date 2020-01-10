num = 5
id(num) -- This will print the address of a variable

a=10
b=a

id(a) will be same as id(b) in Python. If both variable is having same data then both points to same address. This is how Python is more memory efficient.

even id(10) is having same address.

In Python, you can't create a constant. But, you can show the intention by making it Capital. like PI = 3.14

type(PI) will be float. type() is used to know the data type of a variable.

### Data Type

None : which is null in other languages. If a variable is assigned to nothing then it is None.

Numeric : 
a) int -  a=12
b) float - a = 3.5
c) complex - a = 3+5j (where j is underroot -1)
d) bool  - bl = a>b -- False


a= 5.6
type(a) - float
b= int(a) 
type(b) - int

also, we can use float() to convert the int to float

k=8
we can also convert number to complex like complex(b,k) -- 5+8j
"Sequence Category"
List : 
lst = [1,2,3,4,5]
type(lst) - list

Set : 
s = {3,4,5,6,7}
type(s) - set

Tuple : 
tup = (12,11,23,44,55)
type(tup) - tuple

String : 
str = "Rachit"
type(str) - str

Range : 
range(10) - range(0,10)
list(range(0,10)) - [0,1,2,3,4,5,6,7,8,9]

list(range(2,10,2)) - [2,4,6,8]

type(range(10))- range

Dictonary : 
d = {'Rachit':'abc'}

d['Rachit'] - This will give abc
d.get('Rachit') - abc
d.keys() - gives all keys
d.values() - gives all values




