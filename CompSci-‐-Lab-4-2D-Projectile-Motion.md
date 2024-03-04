In this lab we modeled projectile motion with the inclusion of air resistance, which acts in opposition to the movement of the projectile. We then used this to explore the ways that air resistance affects the path of a projectile with properties of mass and radius for differing values of theta. We can visually observe these effects though our subplots.

### Brief Warm-Up
This is a function that calculates a course grade while also taking into account different weights for different inputs such as homework or quizzes. It uses a loop to assign the appropriate weights to each item in the list, then it adds them together for a total and divides by the length of the list. This is useful for data analysis, for instance if you ever need to perform various different calculations on a number of data sets.
```ruby
def course_grade(hw,quiz,mid,final_proj,exam):
  weightedgrades=[]

  for i in hw:
    i*weights[0]
    weightedgrades.append(i)

  for i in quiz:
    i*weights[1]
    weightedgrades.append(i)
  for i in mid:
    i*weights[2]
    weightedgrades.append(i)
  for i in final_proj:
    i*weights[3]
    weightedgrades.append(i)
  for i in exam:
    i*weights[4]
    weightedgrades.append(i)

  hwlen=len(hw)
  quizlen=len(quiz)
  midlen=len(mid)
  final_projlen=len(final_proj)
  examlen=len(exam)

  totallen=hwlen+quizlen+midlen+final_projlen+examlen
  overall=sum(weightedgrades)/totallen
  return overall
```
### Calculating Air Resistance Value
In order to include air resistance in our calculation we first have to determine the actual value of the coefficient of air resistance, which is a value that will vary depending upon factors such as our projectile's area, the density of the air, and C, the drag coefficient, which is typically determined experimentally. The equation for $B_2$ can be derived from this original equation for $F_{drag}$ , $F_{drag} = C \rho A v^2  = B_2 v^2$ , which becomes, $C \rho A  = B_2$

...And here is the conversion of this derivation of $B_2$ into python code:
```ruby
v=math.sqrt(v0x**2+v0y**2)
rho =5
B2=.5*(math.pi*r**2)*rho
```

### Finding Acceleration in x & y 
In order to calculate the value for acceleration in the x or y direction we have to account for the direction of motion of the projectile, since air resistance will always be in the opposite direction of motion. We can accomplish this task with a conditional.

The following code is acceleration in the y direction:
```ruby
def y_acceleration(B2,vy,m):
  g=9.8
  if vy>0:
    ay=-g-(B2*(vy)**2)/m
  else:
    ay=-g+(B2*(vy)**2)/m
  return ay
```

The following code is acceleration in the x direction:

```ruby
def x_acceleration(B2,vx,m):
  if vx>0:
    ax=-(B2*(vx)**2)/m

  else:
    ax=(B2*(vx)**2)/m
  return ax
```

### The Calculate Function
The calculate function will append appropriate values of position in x & y as well as velocity in x & y. But we need to ensure that the acceleration function will stop once the projectile hits the ground. In order to do this we use a while statement such that the loop will repeat _while_ y >= 0. 

```ruby
def calculate(x0, y0, v0x, v0y, dt, B2, m):
    t = [0]
    vx = [v0x]
    vy = [v0y]
    x = [x0]
    y = [y0]
    i = 0
    while y[i] >= 0:
        t.append(t[i] + dt)
        x.append(x[i] + vx[i] * dt)
        y.append(y[i] + vy[i] * dt)
        vx.append(vx[i] + x_acceleration(B2, vx[i], m) * dt)
        vy.append(vy[i] + y_acceleration(B2, vy[i], m) * dt)
        i += 1
    return t, x, y, vx, vy
```

...and the initial values for all these calculations are as follows:
* m=20
*r=0.0762
*g=-9.8
* theta0_deg = 30 # degrees
* theta0 = np.radians(theta0_deg)
* y0 = 100*math.sin(theta0)
* x0 = 0
* v0x = 100*math.cos(theta0)
* v0y = 200*math.sin(theta0)
* dt = .2

these were the results of this particular set of values:
![download](https://github.com/wa07trai/Phys250/assets/134997977/27ef4980-4734-4270-8498-73ca3a96b64a)

We can see that for these plots there is a notable effect of air resistance on the behavior of the projectile. The plots for velocity indicate that for higher velocity values, the projectile's acceleration will start to slow. For lower values this is not as apparent but we can see that a curve is formed in the mid to right-most domain of the plot. If this is not very visually clear, the dot markers are a slightly stronger indicator that the speed is not accelerating as much since the dot's resemble a motion diagram.

### Altering Range With Theta
The benefit of having a coded program like this is that it's very easy to simulate a large number of different scenarios very quickly, so for instance if you want to see the affects of changing theta, the launch angle, you can simply use np.arrange to set up a list of values for theta then you can read off those values using a for loop and plot each value. 

The following code accomplishes this task:
```ruby
theta0_deg = np.arange(15,90,15)
print(theta0_deg)

for i in theta0_deg:
  theta0 = np.radians(i)

  y0 = 100*math.sin(theta0)
  x0 = 0*math.cos(theta0)
  v0x = 700*math.cos(theta0)
  v0y = 700*math.sin(theta0)

  t, x, y, vx, vy = calculate(x0, y0, v0x, v0y, dt, B2, m)
```
I am excluding the plotting code, but it is just simple subplots with labels, title, and legends.
![download](https://github.com/wa07trai/Phys250/assets/134997977/85d780f1-e57d-4177-8497-4a14067a83ed)

This is the main plot.
![download](https://github.com/wa07trai/Phys250/assets/134997977/9d83f52d-c21c-4ac8-aff7-38d1ff2607ea)


### Summary Question

**How does the range vary with the initial angle of the projectile?**
As angle is increased the range increases, but at approximately somewhere in between 30 and 45 degrees this increase in theta will actually produce lower values for the distance. This is different behavior than what we have seen before, with the neglect of air resistance. We know that 45 degrees is the optimal angle for distance, but here that is not the case.
