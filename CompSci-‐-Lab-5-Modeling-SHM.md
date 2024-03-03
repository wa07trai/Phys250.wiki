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
### Calculate
### Main Program
### The Euler-Cromer Solution

![download](https://github.com/wa07trai/Phys250/assets/134997977/0349a9e7-377b-4c68-8910-4316330fc6c1)
![download](https://github.com/wa07trai/Phys250/assets/134997977/b2fb2a46-8c78-444b-a1ff-1ca24767481b)


