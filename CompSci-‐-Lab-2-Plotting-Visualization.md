## Overview
In this lab we used various plotting methods including histograms, 3D plots, scatterplots, and circular plots for functions of sin and cos. Additionally, we practiced importing data and reading in data using columns and rows.

## Goals

***

### Plotting the magnitude and temperatures of stars, there is a labeled portion stating the range of White Dwarf stars within the plot. The axes are inverted.
```ruby
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
# check out the contents of your current directory using
!ls
star_data = np.loadtxt('stars.txt')
# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]

# open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
plt.plot(temp,mag,'b*',alpha=.2)
# plot the points using blue stars
# set alpha=.2 so you can see the points better


# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0,13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.ylabel("Magnitude of Stars")
plt.xlabel("Magnitude of Temperature")

# the sequence in the lower left is white dwarfs

# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
#help(plt.text)
plt.text(6000,15,s='White Dwarfs',
    horizontalalignment='left',
    verticalalignment='bottom')

# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
```
### This is the same plot except using the scatter plot system in MatPlotLib
```ruby
# plot again using the scatter plot command,
plt.scatter(temp, mag, c=temp, cmap='gray')
plt.ylabel("Magnitude of Stars")
plt.xlabel("Temperature of Stars")
ax = plt.gca()
ax.invert_xaxis()
ax.invert_yaxis()
plt.show()
# and color code by the temperature of the star
# note that c=mycolor is how you add color to the scatter plot.
```
### Radial values plotted on a circular graph with various angles and tick marks 
```ruby
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r=np.linspace(0, 2, 200)
# create an array of angles, theta, that is 2*np.pi*r
print(r)
theta=[]

for i in r:
  y=2*np.pi*i
  theta.append(y)

print(theta)

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
### More developed version of the polar plot, except showcasing the behavior of sine and cosine
```ruby
# make another polar plot showing sine and cosine of theta
# let theta range from zero to 2 pi, with 200 steps

theta = np.linspace(0,2*np.pi,200)
r = np.sin(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta, r)

# enter code to plot cos(theta)
r=np.cos(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta, r)

ax.set_rticks([0.25, .5, .75,1])  # Less radial ticks
ax.grid(True)
```
### This code is showing the user how to enter a picture into a plot and display it.
```ruby
# here we are downloading an image from the web using the linux tool wget
# the exclamation point tells us that this is a linux command
!wget http://www.envisionarchitects.com/files/9615/5017/1251/Siena_Obs_3.jpg

# we will use the image reader from matplotlib
# (there are other options - feel free to google)
# enter the image name below
myimage = image.imread("Siena_Obs_3.jpg")

plt.imshow(myimage)
```

### Simple histogram of Data with +-STD and the mean of the data set plotted using a vertical line.
```ruby
import statistics

plt.figure(figsize=(8,6))

gauss_values = np.random.normal(loc=0,size=2000)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a vertical line at the average
plt.axvline()
y=np.average(gauss_values)
x=np.std(gauss_values)
z=y+x
v=y-x
# add code to plot dotted vertical lines at
plt.axvline(z) # average + std
plt.axvline(v)
# average - std
# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?

#mean and standard deviation values start to decrease as sample size increase
```
### Multipanel plot showing sine, cosine, tangent, and all three. Includes a way to zoom in (editing the plot axes)
```ruby
x=np.linspace(0,2*np.pi,1000)

y=np.sin(x)
y2=np.cos(x)
y3=np.sin(x)/np.cos(x)

# Your code here
plt.figure()
plt.subplot(2,2,1)
plt.plot(x,y)

plt.subplot(2,2,2)
plt.plot(x,y2)

plt.subplot(2,2,3)
plt.plot(x,y3)
plt.ylim(-10,10)

plt.subplot(2,2,4)
plt.plot(x,y)
plt.plot(x,y2)
plt.plot(x,y3)
plt.ylim(-10,10)
```
### This is a functional plot that tells us Planck's constant and also the work function 
```ruby
# enter your code here
#read in code from website
!wget http://www-personal.umich.edu/~mejn/cp/data/millikan.txt
#load the data
millikan = np.loadtxt('millikan.txt')
#set frequency to the first column
frequency = millikan[:,0]
#set voltage to the second column
voltage = millikan[:,1]
#plot the data
c = np.polyfit(frequency,voltage,1)
plt.figure(figsize=(7,6))
plt.plot(frequency,voltage,"bo",label="label")
#create best-fit line
xline = np.linspace(np.min(frequency),np.max(frequency),100)
yline = np.polyval(c,xline)
plt.plot(xline, yline)

#work on the equation
slope, intercept = c

work = intercept
e = 1.6*10**-19
h = slope * e

print("work function:")
print(work)
print("Planck's constant:")
print(h)
```
### A 3D plot showcasing an electric charge in a magnetic field perhaps moving in the z direction or across time.
```ruby
fig = plt.figure()
# this plot could descibe a charge moving in a magnetic field that is plotted with anouther dimension z or against the dimension time
# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
```
### This is a random plot
```ruby
t = np.linspace(-10, 10, 100)
sig = 1 / (1 + np.exp(-t))

plt.axhline(y=0, color="black", linestyle="--")
plt.axhline(y=0.5, color="black", linestyle=":")
plt.axhline(y=1.0, color="black", linestyle="--")
plt.axvline(color="grey")
plt.axline((0, 0.5), slope=0.25, color="black", linestyle=(0, (5, 5)))
plt.plot(t, sig, linewidth=2, label=r"$\sigma(t) = \frac{1}{1 + e^{-t}}$")
plt.xlim(-10, 10)
plt.xlabel("t")
plt.legend(fontsize=14)
plt.show()
```



## Figures & Plots
![download (2)](https://github.com/wa07trai/Phys250/assets/134997977/16a90d5d-82fc-4a54-a862-6ea8cafe0c79)
![download (1)](https://github.com/wa07trai/Phys250/assets/134997977/2ad70439-d6a7-4935-88e3-7f06f86c7563)
![download](https://github.com/wa07trai/Phys250/assets/134997977/9c46fb52-2027-4f5b-ba23-2274817fb3a3)
![download](https://github.com/wa07trai/Phys250/assets/134997977/10ffec3c-d120-4a8c-b4c6-78d49652daea)
![download](https://github.com/wa07trai/Phys250/assets/134997977/f45b6df2-2f60-4da8-a5c4-bb2df63fc5e1)
![download](https://github.com/wa07trai/Phys250/assets/134997977/d15d0dda-9347-4e62-b480-abf12b7ab2f6)
![download](https://github.com/wa07trai/Phys250/assets/134997977/d3848c45-ef17-4ded-b432-8d76680803a7)
![download](https://github.com/wa07trai/Phys250/assets/134997977/be663e9f-5379-44eb-8156-8cac84c80a3a)
![download](https://github.com/wa07trai/Phys250/assets/134997977/1c5b8a8b-4165-4fdc-ab31-1b94ee475722)

<html>
<body>
<!--StartFragment-->
Background: describe ODEDefine what an ordinary differential equation is | 1 ptsFull Marks0 ptsNo Marks | 1 ptsFull Marks | 0 ptsNo Marks | 1 pts
-- | -- | -- | -- | --
1 ptsFull Marks | 0 ptsNo Marks
This criterion is linked to a Learning OutcomeBackground: Taylor ExpansionDescribe what a Taylor Expansion is and why it is useful | 1 ptsFull Marks0 ptsNo Marks | 1 ptsFull Marks | 0 ptsNo Marks | 1 pts
1 ptsFull Marks | 0 ptsNo Marks
This criterion is linked to a Learning OutcomeBackground: Euler MethodDescribe the general form of the Euler Method and why this is useful for approximating a solution to a differential equation. | 1 ptsFull Marks0 ptsNo Marks | 1 ptsFull Marks | 0 ptsNo Marks | 1 pts
1 ptsFull Marks | 0 ptsNo Marks
This criterion is linked to a Learning OutcomeThis Lab: Euler methodDescribe how we apply the Euler method to approximate how the number of Uranium atoms declines as a function of time. | 1 ptsFull Marks0 ptsNo Marks | 1 ptsFull Marks | 0 ptsNo Marks | 1 pts
1 ptsFull Marks | 0 ptsNo Marks
This criterion is linked to a Learning OutcomeThis Lab: Analytic SolutionNote that in this particular example, we can solve the equation analytically. Nonetheless, this provides a nice way to introduce the Euler method and examine how some of our numerical choices affect the accuracy of our result. | 1 ptsFull Marks0 ptsNo Marks | 1 ptsFull Marks | 0 ptsNo Marks | 1 pts
1 ptsFull Marks | 0 ptsNo Marks
This criterion is linked to a Learning OutcomeThis Lab: Effect of Time StepDescribe does the time step in the Euler method affect the accuracy of your results. Include the graph that illustrates how the time step affects the accuracy of your results.

<!--EndFragment-->
</body>
</html>