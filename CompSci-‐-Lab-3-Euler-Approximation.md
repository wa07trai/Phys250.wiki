# Overview
In this lab we used the Euler approximation and compared it to the general solution for a differential equation modeling radioactive half-life. We practiced setting up two functions an initialize function and a compute function. The values that were returned from the initialize function were then used for the compute function. We used formatted print statements and the functions np.mean and np.std.

In addition we had to answer the following questions:

**Definition of of an ODE?** An ODE is a differential equation comprised of one or more derivatives of a function with respect to an independent variable.

**What is a Taylor Expansion and why is it helpful?** A Taylor expansion is the sum of n number of terms, where each term is the derivative of the function at a single point. The approximation follows the form:

$$f(x) = f(a) + f'(a)(x - a) + \frac{f''(a)}{2!}(x - a)^2 + \frac{f'''(a)}{3!}(x - a)^3 + \cdots + \frac{f^{(n)}(a)}{n!}(x - a)^n + \cdots$$

This is useful in calculating the value of an entire function at one single point specifically. 


**What is the general form of the Euler method and why is this useful for approximating a solution to a differential equation?**  The principle behind Euler's method for approximating differential equations is that for each step size dt we approximate the differential function by forming a line between the previous x point and the current x point, which also corresponds to an initial y value and final y value. By decreasing the step size we are effectively increasing the accuracy of our approximation by decreasing the length of all these slopes. This is useful because it means we do not need an exact answer to the differential equation, but can approximate one if needed. The form is as follows:
$$y_{n+1} = y_n + \Delta t \cdot f(t_n, y_n)$$


**How was the Euler method applied to approximate how the number of a Uranium atoms decline as a function of time?** In our code we defined the size of dt and calculated how many steps we would need to approximate our function to the point tmax. We observed that increasing dt resulted in a more polygonal graph, while a smaller dt resulted in a smoother, better approximation.

**Compare the analytic solution with the Euler approximation to varying degrees of accuracy, how does timestep affect accuracy?** See above. 

# Functions & Goals

this function takes in a list of numbers and finds the mean and STD and then returns their value
```ruby
def function(x):
  i=np.mean(x)
  j=np.std(x)
  print(i,j)
  return i,j
```
This calculates and returns the array for n_nuclei and t, it returns those values for the compute function 

In order to increase the accuracy of our approximation we can make the tmax value larger or the dt value smaller. We also use the np.zeroes function as a quick way to initialize our list with zeros.

```ruby
def initialize(N0,tau,tmax,dt):
  nsteps = int(tmax/dt)
  t=np.zeros(nsteps)
  n_nuclei= np.zeros(nsteps)
  n_nuclei[0]=N0
  return t, n_nuclei
```
This function utilizes t to recalculate n_nuclei from N0 and returns the appropriate values for n_nuclei for the respective initial conditions.

```ruby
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
This is a function that calculates the equivalent resistance for resistors in parallel.
```ruby
def req_parallel(R1):
   
    zlist = []
    for i in R1:
      z=1/i
      zlist.append(z)   
    r = 0
    for i in zlist:
        r +=i  
        j=1/r
    return j

    print(f"{j}")
```
This function establishes a variable a, that is dependent upon several other currently blank variables
```ruby
def acceleration(P,m,v):
  a=P/(m*v)
  return a 
```
This function initializes the size of our array for time and velocity, which are both dependent upon nsteps.
```ruby
def initialize(v0,tmax,dt):
  nsteps=int(tmax/dt)
  v=np.zeros(nsteps)
  t=np.zeros(nsteps)
  v[0]=v0
  return t, v
```
This function actually goes through and calculates the step size for each velocity variable and time variable in our array of time and velocity.
```ruby
def calculate(t,v,dt,P,m):

  for i in range(1,len(t)):

    v[i] = v[i-1] + acceleration(P,m,v[i-1]) * dt
    t[i] = t[i-1] + dt
  return t, v
```
Initial values
```ruby

P =400
m =70
v0 =4
dt =.1
tmax =200

# call initialize and save output as t,v
t,v=initialize(v0,tmax,dt)
# call calculate, and save output as tnoair,vnoair
tnoair,vnoair=calculate(t,v,dt,P,m)

# plot velocity vs time with a line
plt.plot(t,v)
plt.xlabel("Time")
plt.ylabel("Velocity")
plt.title('Velocity vs Time')
plt.legend()
# be sure to label the x and y axes
# include a legend and figure title
```
Calculated values for acceleration with air resistance 
```ruby
def accel_resist(P,m,v,B2):
  a=P/(m*v)-(B2/m)*v**2

  return a
```
calculated values for velocity with air resistance, note how the function starts from [1], which is the second element in the list. It is skipping the initial value. Also note, the new velocity is calculate based on the old previous velocity value [i-1] + acceleration.
```ruby
def calculate_resist(t,v,dt,P,m,B2):
  for i in range(1,len(t)):
    v[i] = v[i-1] + accel_resist(P,m,v[i-1],B2) * dt
    t[i] = t[i-1] + dt  
  return t,v 
```
This is just the plotting code with the variable outputs assigned in the correct order, which is a mistake I initially made of assigning them in the opposite, wrong order.
```ruby
P =400
m =70
v0 =4
dt =.1
tmax =200
rho =1.225
C =.5
A =.33

# calculate B2
B2 =1/2*C*rho*A

# call intialize, save output as t,v
t,v=initialize(v0,tmax,dt)

# calculate the Euler method with no air resistance
tnoair,vnoair=calculate(t,v,dt,P,m)
# save output as tnoair, vnoair

# call intialize, save output as t,v
t,v=initialize(v0,tmax,dt)
# calculate the Euler method WITH air resistance
tair,vair=calculate_resist(t,v,dt,P,m,B2)

# save output as tair, vair

# open a figure, and make your figure size (6,6)
plt.plot(figuresize=(6,6))
# plot velocity with no air resistance vs time with a solid line
plt.plot(tnoair,vnoair,'-',label="No Air")

plt.xlabel("Time(s)")
plt.ylabel("Velocity w/ No Air(m/s)")
plt.title("Time v Velocity No Air")

# plot velocity with air resistance vs time with a dashed line
plt.plot(tair,vair,"--",label="Air")

plt.xlabel("Time(s)")
plt.ylabel("Velocity w/ Air(m/s)")
plt.title("Time vs Velocity")

plt.legend()
# be sure to label the x and y axes

# include a legend and figure title
```

# Figures

Some points on these figures:

The N_Nuclei vs Time graph shows many plotted points for a variety of timesteps, this leads to increasingly accurate results and plots the points closer together. This is also an important step to take when you are approximating a function since you want to check to make sure that for different time steps it does not affect the shape of your function, since the time steps are independent of the variables in your function.

img src="https://github.com/wa07trai/Phys250/assets/134997977/2073c750-07c3-46e5-b411-e11f66de5313" width="100" height="100">

![download](https://github.com/wa07trai/Phys250/assets/134997977/2073c750-07c3-46e5-b411-e11f66de5313)
![download](https://github.com/wa07trai/Phys250/assets/134997977/2cab9dcc-16e7-487d-b792-b68e0097e68d)
![download](https://github.com/wa07trai/Phys250/assets/134997977/915936a4-d3e6-4faf-8f69-195b9e5603d7)
