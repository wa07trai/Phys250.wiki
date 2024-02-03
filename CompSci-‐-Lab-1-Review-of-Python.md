## Overview
The purpose of this lab was to review basic python scripting techniques such as functions, conditionals, loops, lists, print statements, markdown, proper coding syntax, and plotting. 

## Goals
This is a formatted print statement that cuts off a decimal print to two decimal places
```ruby 
print(f"my ratio = {myratio:.2f}")
```
This is a list that is printing out the 8th entry in the list fib
```ruby
fib = [1,2,3,5,8,13,21,34,55,84]
print(fib[7])
```
This is a print statement for two lists within a single list. It takes the second list then prints the 3rd entry
```ruby
print(mylist[1][2])
```
This code showcases the append function and it's ability to add elements to lists, including lists themselves
```ruby
mylist=[]

mylist.append(['One','Two','Three'])



mylist.append([1,2,3])

combined_list=[]

print(mylist)
```
This is a while loop with a counter of 100 that adds up multiples of 3 and appends them to a list
```ruby
# Use a while loop to print out the even numbers from 0-10 (inclusive)

import numpy as np
myvals = np.arange(11)


list=[]

list.append(myvals)

print(list)

counter = 0

# Use while loop to iterate from 0 to 10
while counter <= 10:
    # Check if the number is even
    if counter % 2 == 0:
        print(counter)

    # Increment the counter
    counter += 1
```
This is a for loop doing a similar process
```ruby
# Use a for loop to add up the multiples of 3 that are less than 100.
list=[]
multiples=[]
for i in range(101):
  list.append(i)

mysum=0

for i in list:
  j=i*3
  if j<100:
     multiples.append(j)
     mysum=mysum+j

print(multiples)

print(mysum)
```
This code combines string elements in a list into one single element
```ruby
# Put all the entries in the following list into a single string and print that string, using a for loop.
words = ['Once upon a ','midnight dreary ','while I pondered ','weak and weary']


mylist=[]

all_string= ""

for i in words:

  all_string += i

print(all_string)

```
These are conditionals using mathematical inequality symbols to allow the program to decide which integer is larger.
```ruby
# Test to see what is larger (without printing the answers to the
# multiplication to the screen)
#


a = 25*32
b = 17*49


if a>b:
  print(a)

elif b<a:
  print(b)

else:
  print("Both are equal")

# 25*32
# or
# 17*49
#
# Print which product is larger to the screen.
```
This is also applicable to strings.
```ruby
# Are these two strings equal? If not write some code to figure out what is different.
x = "00000000000000000000000000000000000000000000000000"

y = "00000000000000000000000000000000000000000000O00000"



if x == y:
  print("yes they are the same")
else:
  print("they are not the same")
```
This is a function that works to convert the input feet to the output miles.
```ruby
# Your code here

feet=100

def feet2miles(feet):
  miles=feet/5280
  print(miles)



# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)
```
Basic plotting with MatPlotLib
```ruby 
from matplotlib import pyplot as plt

t = np.linspace(0,10,10)
plt.figure(figsize=(18,7))


a=[-9.8,-9.8,-9.8,-9.8,-9.8,-9.8,-9.8,-9.8,-9.8,-9.8]
v=15-9.8*t
y=15-9.8*t**2


plt.subplot(1,3,1)
plt.plot(t,a,'cs',markersize=15,label="points")
plt.xlabel("time")
plt.ylabel("acceleration")
plt.title("a vs t",fontsize=10)
plt.legend()

plt.subplot(1,3,2)
plt.plot(t,v,'cs',markersize=15,label="points")
plt.xlabel("time")
plt.ylabel("velocity")
plt.title("a vs t",fontsize=10)
plt.legend()

plt.subplot(1,3,3)
plt.plot(t,y,'cs',markersize=15,label="points")
plt.xlabel("time")
plt.ylabel("position")
plt.title("a vs t",fontsize=10)
plt.legend()
```
Importing math and plotting sine and cosine waves
```ruby 
from math import pi

plt.figure(figsize=(10,4))

x=np.sin(t)
y=np.cos(t)

t=np.linspace(0,2*pi,50)

plt.subplot(1,2,1)
plt.plot(t,x,'cs',markersize=15,label="label")
plt.xlabel("time")
plt.ylabel("sin")
plt.title("sin vs t",fontsize=10)
plt.legend()

plt.subplot(1,2,2)
plt.plot(t,y,'cs',markersize=15,label="l")
plt.xlabel("time")
plt.ylabel("cos")
plt.title("cos vs t",fontsize=10)
plt.legend()
```

This is some text formatting for a textbox in colab.

$a_y=-9.8 m/s$
---
$v=15 m/s -9.8m/s^2*t$
---
$Δy=15m/st-9.8/2m/s*t^2$

## Figures & Plots

![download](https://github.com/wa07trai/Phys250/assets/134997977/504326a1-2f5d-4ec2-b199-fd56eea420b3)

![download](https://github.com/wa07trai/Phys250/assets/134997977/4dc37519-81a4-4d9b-9084-f7e9f5763a4f)
