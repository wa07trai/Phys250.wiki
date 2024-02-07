# Overview
In this lab we used the Euler approximation and compared it to the general solution for a differential equation modeling radioactive half-life. We practiced setting up two functions an initialize function and a compute function. The values that were returned from the initialize function were then used for the compute function. We used formatted print statements and the functions np.mean and np.std.

In addition we had to answer the following questions:

**Definition of of an ODE?** An ODE is a differential equation comprised of one or more derivatives of a function with respect to an independent variable.

**What is a Taylor Expansion and why is it helpful?** A Taylor expansion is the sum of n number of terms, where each term is the derivative of the function at a single point. The approximation follows the form:

$$f(x) = f(a) + f'(a)(x - a) + \frac{f''(a)}{2!}(x - a)^2 + \frac{f'''(a)}{3!}(x - a)^3 + \cdots + \frac{f^{(n)}(a)}{n!}(x - a)^n + \cdots$$


**What is the general form of the Euler method and why is this useful for approximating a solution to a differential equation?**  The principle behind Euler's method for approximating differential equations is that for each step size, $$\Delta t$$ we approximate the differential function by forming a line between the previous x point and the current x point, which also corresponds to an initial y value and final y value. By decreasing the step size we are effectively increasing the accuracy of our approximation by decreasing the length of all these slopes. This is useful because it means we do not need an exact answer to the differential equation, but can approximate one if needed. The form is as follows:
$$y_{n+1} = y_n + \Delta t \cdot f(t_n, y_n)$$


**How was the Euler method applied to approximate how the number of a Uranium atoms decline as a function of time?** In our code we defined the size of dt and calculated how many steps we would need to approximate our function to the point tmax. We observed that increasing dt resulted in a more polygonal graph, while a smaller dt resulted in a smoother, better approximation.

**Compare the analytic solution with the Euler approximation to varying degrees of accuracy, how does timestep affect accuracy?** See above. 

# Functions & Goals

this function takes in a list of numbers and finds the mean and STD and then returns their value
```ruby
#this function takes in a list of numbers and finds the mean and STD and then returns their value

def function(x):
  i=np.mean(x)
  j=np.std(x)
  print(i,j)
  return i,j
```
This calculates and returns the array for n_nuclei and t, it returns those values for the compute function 

In order to increase the accuracy of our approximation we can make the tmax value larger or the dt value smaller. We also use the np.zeroes function as a quick way to initialize our list with zeros.

```ruby
import math
tau=math.tau




def initialize(N0,tau,tmax,dt):
   # This will be the size of our timesteps
  nsteps = int(tmax/dt)
  t=np.zeros(nsteps)
  n_nuclei= np.zeros(nsteps)
  n_nuclei[0]=N0
  return t, n_nuclei
```
This function utilizes t to recalculate n_nuclei from N0 and returns the appropriate values for n_nuclei for the respective initial conditions.

```ruby
#This function takes in the inputs and loops over the length of the t array, making the calculations on n_nuclei and t
def calculate(t,n_nuclei,dt,tau):
  for i in range(1,len(t)):

    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt

  return t,n_nuclei
```
This is the plot for the analytic function vs the approximation.
```ruby
plt.figure()
plt.plot(t,n_nuclei)
plt.xlabel("time")
plt.ylabel("number nuclei")

# plot the analytic solution using a solid black line
import math

y_analytic= N0*np.exp(1)**(-t/tau)

plt.plot(t,y_analytic)
```
This is the code for plotting a group of subplots with various values of dt, leading to 3 different plots of varying accuracies in the approximation of the half life function.

```ruby
# code to get number of nuclei and time for dt = 0.05 s
plt.tight_layout()
dt=.05
t,n_nuclei=initialize(N0,tau,tmax,dt)
t,n_nuclei=calculate(t,n_nuclei,dt,tau)
y_analytic= N0*np.exp(1)**(-t/tau)
plt.figure()
plt.subplot(2,2,1)
plt.plot(t,n_nuclei)
plt.xlabel("time")
plt.ylabel("number nuclei")
plt.subplot(2,2,1)
plt.plot(t,y_analytic)
plt.legend()

# code to get number of nuclei and time for dt = 0.2 s
plt.tight_layout()
dt=.02
t,n_nuclei=initialize(N0,tau,tmax,dt)
t,n_nuclei=calculate(t,n_nuclei,dt,tau)
y_analytic= N0*np.exp(1)**(-t/tau)

plt.subplot(2,2,2)
plt.plot(t,n_nuclei)
plt.xlabel("time")
plt.ylabel("number nuclei")
plt.subplot(2,2,2)
plt.plot(t,y_analytic)
plt.legend()

# code to get number of nuclei and time for dt = 0.5 s
plt.tight_layout()
dt=.5
t,n_nuclei=initialize(N0,tau,tmax,dt)
t,n_nuclei=calculate(t,n_nuclei,dt,tau)
y_analytic= N0*np.exp(1)**(-t/tau)

plt.subplot(2,2,3)
plt.plot(t,n_nuclei)
plt.xlabel("time")
plt.ylabel("number nuclei")
plt.subplot(2,2,3)
plt.plot(t,y_analytic)
plt.legend()
```

# Figures
![download](https://github.com/wa07trai/Phys250/assets/134997977/2073c750-07c3-46e5-b411-e11f66de5313)
![download](https://github.com/wa07trai/Phys250/assets/134997977/2cab9dcc-16e7-487d-b792-b68e0097e68d)
