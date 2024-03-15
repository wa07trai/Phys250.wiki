The goal of this lab was to numerically calculate the area under a curve using a trapezoid approximation for the integration method rather than a rectangle. This method provides a better estimation of the area under the curve because it brings the approximation closer to the line of the function. We then used this method to calculate the area for a half-circle in addition to a gaussian distribution or normal distribution. 

Trapezoid Integration Function:
 The following code is the trapezoid integration function, it takes in an array of y values and and array of x values, it utilizes the area of a trapezoid equation:
$$Area= \frac{Base_1+Base_2}{2}*h$$
```ruby
def trap(x, y):
    area = 0
    for i in range(1, len(x)):
        area += (x[i] - x[i-1]) * (y[i-1] + y[i]) / 2
    return area
```

Area Under Half Circle:
In order to test our function against a known area, we will write a quick function for a half circle based on the following equation:
$$y=\sqrt{r^2-x^2}$$, where r=2.
```ruby
def mycircle(x,r=2):
  y=np.sqrt(r**2-x**2)
  return y
```
The following code is just inputs for our half circle area function:
```ruby
x=np.linspace(-2,2,100)
area=trap(x,mycircle(x))
print(f'This is the area of the trapezoid: {area: .5f}')
```
Which prints: "This is the area of the trapezoid:  6.27644"


We then determined the accuracy of our approximation using the equation for percent error:
$ \delta = | \frac{V_approximated -V_exact}{V_exact} | * 100% $

```ruby
known= (np.pi*2**2)/2
error= ((known- area)/known)*100
print(error)
```
This calculated an error of 1%.

The impact of the spacing will change the accuracy of the approximation, since smaller step sizes will result in closer approximations since there is less unfilled space between the line and the curve of the function being approximated. With a domain of say 1000 steps, we can see that running our function again and re-calculating our error we get only a percent of .03%.

Integral of Gaussian Distribution:

The following equation is the standard form of the normal distribution
$  f(x) = \frac{1}{\sqrt{2 \pi} \sigma} e^{-\frac{1}{2}\left(\frac{x-\bar{x}}{\sigma}\right)^2} $

where:
* $\bar{x}$ is the average of a distribution
* $\sigma$ is the standard deviation of the distribution

...and the following is this equation converted into code:
```ruby
def mygauss(x,mean,sigma):
  fx=(1/(np.sqrt(2*math.pi)*sigma))*np.exp((-1/2)*(x-mean/sigma)**2)
  return fx
```
<div style="display: flex; justify-content: space-between;">
    <img src="https://github.com/wa07trai/Phys250/assets/134997977/04083f46-2851-43ac-ba71-ad6b0d51929a" alt="Image 1" style="width: 30%;">
    <img src="https://github.com/wa07trai/Phys250/assets/134997977/f03bc57a-96f2-4681-b729-bc2297dbc3f0" alt="Image 2" style="width: 30%;">
    <img src="https://github.com/wa07trai/Phys250/assets/134997977/8cdadda1-c491-4f9e-9594-3d6fd4af8594" alt="Image 3" style="width: 30%;">
</div>



When plotting this function for various values of sigma, we can see that as the domain between the lower bound to the upper bound increases the function gets sharper.



Python Build-In Functions:


Area using Monte Carlo:
We can calculate the area under a half-circle using the Monte Carlo method, which relies on random sampling. It will generate a number of points and then compute whether or not the point is inside the figure. We can make a plot of this showing the points that are within the function and the points that are outside the function with different colors. 
