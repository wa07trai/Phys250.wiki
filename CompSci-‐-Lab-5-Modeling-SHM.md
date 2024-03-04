The topic of this lab was determining and comparing an analytic solution to actual recorded data values from a mass attached to a spring undergoing SHM. It covered the process of reading in data and matching an analytical solution to a real-life data set, making adjustments as needed so that both matched each other to a reasonable degree.

The equation we will be using for the majority of this lab is one that is used to describe the motion of a mass on a spring. 

$$ x(t) = A cos(\omega t - \phi) $$

The variables and all their relevant info are included below.

| Symbol | Name |Units | Description |
|----------|----|------|-----|
| x        | position | m | position of mass |
| A        |  Amplitude  | m | How far the spring moves in y-dir'n, up or down |
| $\omega$ |  Angular frequency/velocity  | rad/s | distance moved (in radians) per unit time |
| $\phi$   |  Phase shift  | rad | Initial conditions for the staring angle of the motion, left/right shift |


## Part 1

### Reading in Data

In order to determine what our plot looked like for the real-life motion tracked mass on a spring we needed to first record the spring oscillating up and down with a motion sensor, then record the data in a formatted text document, then read the data in according to it's structure.

The following was our setup for the motion tracking:

<img src="https://github.com/wa07trai/Phys250/assets/134997977/ee106351-efed-4606-a47d-e3fd47369ef7" width="300" />



The following code shows this process:
```ruby
from google.colab import files
uploaded = files.upload()
for fn in uploaded.keys():
  print('User uploaded file "{name}" with length {length} bytes'.format(
      name=fn, length=len(uploaded[fn])))
```
this is used to generate a button to import our file into colab
```ruby
from astropy.table import Table
data = Table.read("Spring-data (1).csv")
```
this reads the imported data 
```ruby
print(data[:5])
```
This code specifically helps me see what the data looks like for the first 5 rows
```ruby
time = data["Data Set 1:Time(s)"]
position = data["Data Set 1:Position(m)"]

position-np.mean(position)
```
And now we save the data to arrays with easy identifiable names. We also take the mean of the data so we can center our plot around that mean.

Here is the plot of the data:
![download](https://github.com/wa07trai/Phys250/assets/134997977/b8c8faa3-7eed-495b-9a71-3e912a55f721)
You'll notice I've plotted some horizontal lines and vertical lines as well. This is so that I can better approximate the period and amplitude of this spring for my analytical solution

### The Analytic Solution

I approximated the values for A and T to be:

* A= (0.622)-(0.540)
* T= 1.27 

I then calculated the value for omega which is simply $\frac{2 \pi}{T}$

I needed to define a function afterwards that utilized the full equation for SHM, this gave me more control in shifting the plot of my analytic solution around or increasing/decreasing the frequency of the circular motion.

```ruby 
def positionSHO(A,omega,phi,t):
  positionananalytic = A * np.cos(omega * t - phi)

  return positionananalytic
```

I also very quickly included the np.mean into a new calculation for position which better centered the graph
```ruby
newPosition=position-np.mean(position)
```
After playing around with values I determined that this was a reasonable fit to the recorded data:

![download](https://github.com/wa07trai/Phys250/assets/134997977/b12e9cb4-4c84-4c46-a251-69ba8688dd24)

### Calculated Values For Variables
This part of the lab just involved basic calculations for the following variables
* k - the spring constant 
* x0 - initial position
* vx0 initial velocity, in x-dir'n

```ruby
m=.1
k= (omega**2)*m

# calculate intial position here
print(newPosition[0])

print((newPosition[1]-newPosition[0])/(time[1]-time[0]))
newPosition[1]
```

## Part 2

In this section of the lab we plot the motion of a mass on a spring using our analytically determined function, this time we plot for many cycles and see that our analytic solution is not accurate to our model and that we need to employ a new method to match the two once again. 

### Initialize 

we should initialize a value for acceleration, which will be dependent upon k, m, and dx.

This formula for acceleration:
$a= \frac{-k}{m*dx}$

Is easily converted into this python:
```ruby
def acceleration(k,m,dx):
  """
  description: This function takes in k m and dx and calculates the acceleration value by relating the force of a spring to the spring constant and the displacement.
  This is based of Hookes Law

  parameters: (k,m,dx)

  return:
  acceleration of the spring
  """
  a=-k/m*dx
  return a
```

next we need to set up the initial values for position and velocity arrays as well as the arrays themselves.

```ruby
def initialize(x0,v0,tmax,dt):
  nsteps = int(tmax/dt)

  t=np.zeros(nsteps)
  xpos=np.zeros(nsteps)
  xvel=np.zeros(nsteps)

  xpos[0]=x0
  xvel[0]=v0

  """
  description: This function takes in x0,v0,tmax,and dt and calculates the time position and velocity arrays, initializing them using np.zeros and nsteps , it uses euler approximation
  in order to calculate the next value for positiion or velocity at time dt by adding the previous value

  parameters: x0,v0,tmax,dt

  return:t,x,v

  """
  return t,xpos,xvel
```

### Calculate
This is the calculate function it calculates the position values by referring to the previous value of velocity
 
```ruby
def calculate(t,xpos,xvel,k,m,dt):
  """
  description: This function takes in the inputs and returns a calculated array for position and velocity based off the formula for motion on a spring. It uses the euler method
  to approximate these values calculating acceleration such that it is always accelerating the object opposite the direction of motion

  parameters:(t,xpos,xvel,k,m,dt

  return: time, xpos, and xvel
  """
  #f=-kx
  #a=(-kx)/m
  xeq=0

  for i in range(1, len(t)):
        dx = xpos[i-1]

        t[i] = t[i-1] + dt
        xvel[i] = xvel[i-1] + acceleration(k, m, dx) * dt
        xpos[i] = xpos[i-1] + xvel[i-1] * dt
  return t,xvel,xpos
```

### Main Program
These will be the values for our model:

* x0 = 0.06458216551506868
* v0 = 0.24000048637390137
* A =.085
* m =.1
* T =1.25
* dt = T/100
* tmax =5*T
* omega=(2*math.pi)/T
* k= (omega**2)*m
* A=.085
* phi=math.pi/4

This is the plot of our model:
![download](https://github.com/wa07trai/Phys250/assets/134997977/8476a833-3975-48d5-b1e1-35a57af665b1)

Clearly there is an issue with our analytic solution (NOTE: I accidentally labeled wrong analytic should be experimental), since the solution we found is now increasing in amplitude as time passes.

More specifically if we check with the equation for energy of mass on a spring:

$E = \frac{1}{2}m v_x^2 + \frac{1}{2} k x^2$

We can see that as the amplitude is increasing the overall energy of the system is increasing.

### The Euler-Cromer Solution
In order to fix this issue we must use a new method of calculation, the Euler-Cromer method, which takes the current value of velocity, not the previous value, and uses that instead to calculate the new position for the position array.
```ruby
xpos[i] = xpos[i-1] + xvel[i] * dt
```
...and using this method results in the following graph:
![download](https://github.com/wa07trai/Phys250/assets/134997977/b2fb2a46-8c78-444b-a1ff-1ca24767481b)

It's not very clear but both my analytic solution and data are plotted extremely closely on top of one another.


