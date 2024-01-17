Welcome to the Phys250 wiki!


Python Review

We imported modules, explored for loops and while loops, tested functions, created functions that tested for values, used arrange, linspace. We also made graphs with subplots. 

```
def lucky7(test_number):
  if(test_number >10):
      print("too high")
      return 99

  elif(test_number<1):
    print("too low")
    return -99

  elif(test_number==7):
    print("lucky guess")
    return 1

  else: 
    print("too bad") 
    return 0
```