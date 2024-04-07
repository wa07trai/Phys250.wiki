Summary: During this lab, we used the Fourier transform to simplify the audio inputs from audio files. The Transform changes the domain from time to frequency, which then shows a plot with any extra noise visible as a spike on the upper section of domain, and also add noise to the plots of musical instruments.


The following is code is a function that applies the Fourier Transform to the input.
```ruby
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  N=len(y)
  c=np.zeros(N//2+1,complex)
  for n in range (N//2+1):
    for m in range(N):
      c[n]+=y[m]*np.exp((-2j*np.pi*m*n)/N)

  return c
```
The following code plots the sum of cosine waves, which is then put into the dft function we made that performs a Fourier Transform on the data.

```ruby
# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {o}")
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)
plt.legend()
plt.xlabel('Range')
plt.ylabel('Domain')
plt.title('Sum of Cosine Waves')
print(y)
```

We also compared the function for Fourier Transforms against the function for dft, which plotted each graph directly on top of each other
![download](https://github.com/wa07trai/Phys250/assets/134997977/e0872860-bbc8-451c-af2a-c93dd39c0550)

This is the code to add noise to a sine wave using the sum of a number of smaller sine waves

```ruby
t=np.linspace(0,4,100)
T=1
omega=(2*np.pi)/T
omega_2=10*(2*np.pi)
omega_3=15*(2*np.pi)

y=np.cos(omega*t)
y2=1/10*np.cos(omega_2*t)
y3=1/15*np.cos(omega_3*t)

sum_y=y+y2+y3
```

We then want to take the fft to filter out the added noise by cutting out frequencies above a certain threshold.

```ruby
n=len(t)
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample

frequency=np.arange(int(n/2)+1)*df



y_fourier=np.fft.fft(sum_y)
y_fourier=y_fourier[:51]

```

