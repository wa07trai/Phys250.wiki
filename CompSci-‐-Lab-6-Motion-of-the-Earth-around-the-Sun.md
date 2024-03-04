in this lab we modeled the motion of the Earth around the Sun using variables of velocity and position. Through this model we were able to discover how different velocity values affect the motion of the Earth and it's radius relative to the Sun.

### Initialize, Calculate, Plot Functions

The initialize function is used to initialize arrays for x,y,vx,vy, and time. The np.zeros function places zeros in the arrays which have a length of nsteps. It then inputs the initial value into the start of the array, which is the 0 position.
```ruby
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  x=np.zeros(nsteps)
  y=np.zeros(nsteps)
  vx=np.zeros(nsteps)
  vy=np.zeros(nsteps)

  x[0]=x0
  y[0]=y0
  vx[0]=v0x
  vy[0]=v0y

  return time, x, y, vx, vy
```
Since we will be using values of radius in our plots and calculations we should write a function to convert x and y values into radius, r. We can accomplish this via this equation for overall magnitude:

$radius = \sqrt{x^2+y^2}$

Converted into code it is written as:
```ruby
def distance(x,y):

  r= np.sqrt(x**2 + y**2)
  return r
```

We now need to calculate the actual values for the x,y, vx, and vy arrays using a calculate function, which will also append the values to the initialized arrays.

The formula we will be basing our calculate function off is
$V_{x,y} =v+ \frac{4 \pi^2 * x/y}{r_{se} ^3}$

The calculate function is as follows:
```ruby
def calculate(time, x, y, vx, vy, dt, cromer=True):
    for i in range(1, len(time)):
        time[i] = time[i-1] + dt
        r_se = math.sqrt(x[i-1]**2 + y[i-1]**2)
        vx[i] = vx[i-1] - (4 * math.pi**2 * x[i-1]) / (r_se**3) * dt
        vy[i] = vy[i-1] - (4 * math.pi**2 * y[i-1]) / (r_se**3) * dt

    if cromer == True:
      x[i]= x[i-1] + vx[i] * dt
      y[i]= y[i-1] + vy[i] * dt
    else:
      x[i]= x[i-1] + vx[i-1] * dt
      y[i]= y[i-1] + vy[i-1] * dt
    return time, x, y, vx, vy
```

In this instance I am assuming we will be utilizing the Cromer method of approximation, since this method works better for plots with a longer time scale.

Function for plots:

```ruby
def make_plots(time, x, y, vx, vy):

  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)
  plt.subplot(1,3,1)
  plt.scatter(x,y,c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
####################################################################################
  plt.subplot(1,3,2)
  r = np.sqrt(x**2+y**2)
  plt.plot(time,x,label="x position (AU)")
  plt.plot(time,y,label="y position (AU)")
  plt.plot(time,r,label="r (AU)")
  plt.xlabel('time(yrs)')
  plt.ylabel('Distance(AU))')
  plt.legend()
####################################################################################
  plt.subplot(1,3,3)
  v=np.sqrt(vx**2+vy**2)
  plt.plot(time,vx,label="vx position (AU/Yr)")
  plt.plot(time,vy,label="vy position (AU/Yr)")
  plt.plot(time,v,label="|v| position (AU/Yr)")
  plt.xlabel('time(yrs)')
  plt.ylabel('Velocity')
  plt.legend()
```

A few things to note here: 
1. The use of `plt.subplots_adjust(wspace=.35)` which spaces out the figures appropriately
2. `plt.colorbar(label="Time (yr)")` which creates a visual initiator on the side that has a color shift for all respective values of the domain, time. It's similar in function to a color map

### Results
Here is the result for the first graph:

![download](https://github.com/wa07trai/Phys250/assets/134997977/96773c0f-5e0f-45dd-92df-f58fd5a4884e)

we can see that the orbit is perfectly circular since our initial velocity in the y dir'n is set to allow only one orbit (in A.U.) per year. Another way we can tell this is because the value for radius stays completely constant the entire cycle, meaning that at no point does the Earth start moving away from the Sun. 

![download](https://github.com/wa07trai/Phys250/assets/134997977/cd96a747-d252-4fda-b865-204ac30b91cb)

The graph above shows a slight modification to the initial y velocity value, +1, exactly. This modification has a notable effect on the motion of the Earth. We see in plot #1, that the orbit is now somewhat elliptical. plot #2 shows us that the radius is changing and following a sine wave structured movement. 

![download](https://github.com/wa07trai/Phys250/assets/134997977/c7cca2ed-ab0e-4030-a289-3a9674994f75)

Slowing down our initial orbital velocity creates another interesting graph. Most notably, we can see that the frequency with which the Earth is approaching a moving away from the sun is increased significantly 




![download](https://github.com/wa07trai/Phys250/assets/134997977/a98fc58c-9102-4460-8bfc-590100353153)


The above graph is a test of our model's stability over multiple orbits. If the model is stable then we will have a fairly consistent result for radius as the points will be plotted on top of one another.

### Questions

***

### Question 1
**Describe the Earth's orbit.  How does the radius change with time?  How does the magnitude of the velocity or speed change with time?** For the first plot, the radius does not change at all, it remains a perfect circle. The total magnitude of the velocity doesn't change either since the model has no specific perihelion in it's orbit.

### Question 2

**Describe what happens to the Earth's orbit when you increase the initial velocity.  Describe how the distance between the Earth and Sun changes with time.  Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?**

As you increase the initial velocity the orbit becomes more elliptical. The distance from the sun is greatest when the earth is on either side of the ellipse and decreases as x goes to 0 from either the left or the right of the plot. Earth's speed is greatest when it is not turning around on either corner of the ellipse, it moves faster on the flatter portion where the rate of y values changing in relation to x values is smallest. Comparing the two graphs we see that when r is smallest the total velocity will be greatest and when the distance is greatest the total velocity will be smallest.

**Describe what happens to the Earth's orbit when you decrease the initial velocity. Describe how the distance between the Earth and Sun changes with time.  Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?**

Likewise we see the same behavior when the velocity is decreased it also produces an elliptical shape exhibiting the same behavior, except the frequency of the Earth approaching or moving away from the Sun increases.

**Kepler's 1st Law states that the planets orbit the Sun in elliptical orbits, with the Sun at one of the foci.  Are your modeling results consistent with Kepler's 1st Law?  What determines if a planet or other solar system body orbits in a circular or elliptical orbit?**

My modeling results appear consistent with Kepler's first law. The determining factor for whether a planet orbits in a circular or elliptical orbit appears to be it's velocity. It must be precisely a factor of the specific value of 2*pi*n in order to be a circular orbit.

**Kepler's 2nd Law states that planets sweep out equal area in equal time.  This means that planets travel faster when they are closer to the Sun, and slower when they are further from the Sun.  Are your modeling results consistent with Kepler's 2nd Law?**

My results also demonstrate Kepler's 2nd law, since the velocity graph is showing that the velocity of the Earth increases when it approaches the Sun, and decreases when it is furthest from the Sun.

### Question 3

**Does the orbit stay stable?  If the orbit stays stable, then the points from multiple orbits will fall on top of each other.**

The orbit does not stay stable when using the euler method, it actually increases the radius of the orbit over time, and means that they system is gaining energy. The radius increases and the speed will slowly decrease. This would be consistent with the modeling results for a pendulum on a spring, in which the energy of the system gradually increased. With these results it is clear that the euler method is not an appropriate choice for modeling planetary motion over long periods of time.

***


### Comparison of Euler-Cromer vs Euler

Let's observe how the Euler method will behave over long periods of time for this model.
![download](https://github.com/wa07trai/Phys250/assets/134997977/78c0a753-78cc-4acd-8823-60057b34334c)

We can see here that the radius of the orbit is gradually increasing meaning that the system is gaining potential energy, when it really should remain in a stable orbit.

