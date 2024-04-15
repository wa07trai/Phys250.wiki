In this lab we modeled the random walk using a Monte Carlo simulation in one dimension, two dimensions, and we also modeled diffusion. The random walk is a simulation of a point that randomly moves left right or up and down by a set unit size. 
# Part 0

The following function takes a random number from 1 - 6, and then returns that number. We can then call this function a number of times to see the distribution of the most common number for varying amounts.
```ruby
def rolldie():
  rand_number=np.random.randint(low=1,high=6)
  return rand_number
```

```ruby
for i in range(10):
  rand_number=rolldie()
  rand_number_ten.append(rand_number)

for i in range(100):
  rand_number=rolldie()
  rand_number_hund.append(rand_number)

for i in range(1000):
  rand_number=rolldie()
  rand_number_thous.append(rand_number)
```
The following code plots the histograms of the data, with a reasonable number of bins to display the numbers 1-6
```ruby
plt.hist(rand_number_ten,bins=ybins,color='black')
plt.title("Ten Random Numbers")
plt.xlabel("Domain")
plt.ylabel("Range")
```
![download](https://github.com/wa07trai/Phys250/assets/134997977/3a048178-f8bb-45c8-b320-9ae62444f53d)

# Part 1 1D Random Walk

The following is the code for the random walker in 1D, it moves either left or right 1 unit.
```ruby
def randomwalker(Nsteps=100,stepsize=1):
  x=np.zeros(Nsteps)
  for i in range(1,Nsteps):
    rand_num=np.random.random()
    if rand_num<.5:
      #subtract 1 from the previous position
      x[i]=x[i-1]-1
    else:
      x[i]=x[i-1]+1
  return x
```
![download](https://github.com/wa07trai/Phys250/assets/134997977/a54e65ea-f47d-4878-a8dc-14487f4cb392)

And the following plot shows two random walkers:

![download](https://github.com/wa07trai/Phys250/assets/134997977/d895f69f-b91f-495a-b05e-f763fbb5caee)

The average of the square of the distance, shows that a greater slope is correlated to a larger step size. 

# Part 2 2D Random Walk

In the next part, we modeled the position in two dimensions:

```ruby
def randomwalker2d(Nsteps=100,stepsize=1):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)

  for i in range(1,Nsteps):
    direction = np.random.random()*2*np.pi
    xnew = x[i-1] + stepsize*np.cos(direction)
    ynew = y[i-1] + stepsize*np.sin(direction)

    x[i] = xnew
    y[i] = ynew
  return x,y
```
It takes a random angle based on cosine and sine, and appends it to the list of positions.
![download](https://github.com/wa07trai/Phys250/assets/134997977/270c6aef-164d-455b-bb72-2622daa04561)


# Part 3 Modeling Brownian Motion

In this section we modeled Brownian motion which is the motion of a particle as it is being collided with molecules in random directions, this creates a "jittering" motion that is similar to the random walk. In the following code, we confine the particle to a 10 unit box. 

The following code uses a while loop to keep the current x and y position within box 
```ruby
L=10

def randomwalker2dbox(Nsteps=100,stepsize=1):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)

  x[0]=L/2
  y[0]=L/2
  
  ynew = y[i-1] + stepsize*np.sin(direction)
  xnew = x[i-1] + stepsize*np.cos(direction)

  while (xnew>0) or (xnew<L) or (ynew>0) or (ynew<L):

    for i in range(1,Nsteps):
      direction = np.random.random()*2*np.pi
      xnew = x[i-1] + stepsize*np.cos(direction)
      x[i] = xnew
    
    for i in range(1,Nsteps):
      direction = np.random.random()*2*np.pi
      ynew = y[i-1] + stepsize*np.sin(direction)
      y[i] = ynew
  return x,y
```
 # Part 4 Animating Brownian Motion