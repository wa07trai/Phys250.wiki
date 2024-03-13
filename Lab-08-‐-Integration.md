The goal of this lab was to numerically calculate the area under a curve using a trapezoid approximation for the integration method rather than a rectangle. This method provides a better estimation of the area under the curve because it brings the approximation closer to the line of the function. We then used this method to calculate the area for a half-circle and a gaussian distribution. 

Trapezoid Integration Function:

The function for the integration is as follows:
```ruby
def trap(x, y):
    area = 0
    for i in range(1, len(x)):
        area += (x[i] - x[i-1]) * (y[i] + y[i-1]) / 2
    return area
```
this function takes in an array of x and y values and calculates a delta value for the length on the x and y the area of a trapezoid is a=1/2*h*(b1+b2) where the x value is the height and the y delta value is the magnitude of 1 of the 2 bases.

Area Under Half Circle:
We estimated the area under a circle using the function using np.linspace to create a domain between -2 and 2 with 100 divisions. 


We then determined the accuracy of our approximation using the equation for percent error:
$ \delta = | \frac{V_approximated -V_exact}{V_exact} | * 100% $


known= (np.pi*2**2)/2
error= ((known- area)/known)*100
print(error)

Integral of Gaussian Distribution:
$  f(x) = \frac{1}{\sqrt{2 \pi} \sigma} e^{-\frac{1}{2}\left(\frac{x-\bar{x}}{\sigma}\right)^2} $

![download](https://github.com/wa07trai/Phys250/assets/134997977/1a7237f3-6ed7-4413-a8a4-889936b710fc)
![download](https://github.com/wa07trai/Phys250/assets/134997977/db86e352-a8fb-4882-af0f-32c84e5ff918)
![download](https://github.com/wa07trai/Phys250/assets/134997977/6e8ed290-052b-4250-b969-f608aa7fb3a0)

We can see that as the domain between the lower bound to the upper bound increases the function gets sharper.

Where:
* $\bar{x}$ is the average of a distribution
* $\sigma$ is the standard deviation of the distribution

Python Build-In Functions:

We can also use the built-in functions from scipy to integrate.

```ruby
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid
# set up x and y arrays for the half circle
x=np.linspace(-2,2,100)

# call scipy.integrate.trapezoid to perform the integration
areatrapezoid=trapezoid(mycircle(x),x,1)
# print your result and the expected answer in a formatted print statement
print(f'this is the approximated area of a trapezoid:{areatrapezoid} and this is the actual value for the area:{(math.pi*2**2)/2}')
```

Area using Monte Carlo:
We can calculate the area under a half-circle using the Monte Carlo method, which relies on random sampling. It will generate a number of points and then compute whether or not the point is inside the figure. We can make a plot of this showing the points that are within the function and the points that are outside the function with different colors. 
