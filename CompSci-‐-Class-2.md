### ## Goal

The goal of this lab is to write functions that solve for eq_resistance for resistors in parallel and check our work more effectively by using a math import that truncates the amount of decimals needed in the expected solution for an assert function.

***

### ## Overview 

Functions used:

This is a function for specifically 3 inputs .
```def basic_resistors(R1,R2,R3):
  R_tot=1/R1+1/R2+1/R3
  R_final=1/R_tot
  return
```

This is a function for n inputs taken as a list.
```
def resistors(R):
  R_sum=0 #The sum should be set to 0 inside the function
  for i in R:
    R_sum += 1/i
  R_eq=1/R_sum
  return R_eq
#This function returns R_eq, description etc

"""
PARAMS: 
rlist : ist of resistors, with resistance in ohms

RETURN:
Req: returns the equvalent resitance
"""
```

### ## Important Figures
![Screenshot 2024-01-25 112034](https://github.com/wa07trai/Phys250/assets/134997977/d29e59cf-b76f-467b-8c38-d7e41e8c1a7f)

![Screenshot 2024-01-25 112048](https://github.com/wa07trai/Phys250/assets/134997977/9544c694-6d0a-4417-86fb-ac1e5a35e257)
