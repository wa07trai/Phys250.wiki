# background
In this lab we modeled the motion of Earth around the Sun and also included the gravitational pull from Jupiter. The code includes all the input values used with the Earth-Sun model, but also includes Jupiter's input values. R_ej is calculated by taking the difference between the radius of the earth (using x and y components) and the radius of Jupiter (likewise using x and y components). The velocity of earth is re-calculated by taking into account the gravitational pull with relation to Earth and the velocity of Jupiter is calculated taking into account the gravitational pull of Jupiter from earth. 

# Equations
$v=\frac{distance}{time}=\frac{2\pi r}{T}$

$eccentricity=e=\frac{c}{a}=\sqrt{1-\frac{b}{a}^2}$

if e = 0 the orbit becomes circular since the ratio of $\frac{b}{a}$ is equal to 1 






# Application in code

### Initialize:

```
def initialize(x0,y0,x0_j,y0_j,v0x,v0y,v0x_j,v0y_j,tmax,dt):
.
.
.
  x[0]=x0
  y[0]=y0
  vx[0]=v0x
  vy[0]=v0y

return time, x, y, x_j, y_j, vx, vy, vx_j, vy_j
```

I changed the input, return variables, and initial values of the initialize function to take into account the new variables for Jupiter. 

The distance function remains the same since it is simply a difference between the x and y values for input.

### Calculate

```

```

### make_plots

### main

* x0 =  1 (A.U.)
* y0 =  0 (A.U.)
* v0x = 0 (A.U./Yrs)
* v0y =  2*math.pi (A.U./Yrs)
* tmax = 12 (Yrs)
* dt = .001 

* x0_j =  5 (A.U.)
* y0_j =  0 (A.U.)
* v0x_j = 0 (A.U./Yrs)
* v0y_j =  2*math.pi*5.2 (A.U./Yrs)
