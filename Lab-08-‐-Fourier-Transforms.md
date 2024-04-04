## Overview

In this lab we looked at ways of analyzing and simplifying summed waves via a Fourier Transform. This transform takes the domain of time and changes it to a domain of frequency. This domain change allows us to see more clearly individual waves at specific frequencies, rather than a complex sum wave. Through this transform we saw ways of determining the period of highest activity for sunspots, determine the differences in frequencies between two types of instruments playing the same note. And though a large sum of waves with odd multiples of phi in either a sine or cosine wave we were able to approximate the shape and functionality of a "square wave".


## Part 1 Sum Waves

The following is the general form of a wave function:
$$f(t) = A cos(\omega t + \phi)$$

The components are as follows:
* A  Amplitude How far the spring moves in y-dir'n, up or down 
* $\omega$ Angular frequency/velocity distance moved (in radians) per unit time 
* $\phi$ Phase shift Initial conditions for the staring angle of the motion, left/right shift
* time

We took this general form and made three waves of increasing frequency as seen below:
![download](https://github.com/wa07trai/Phys250/assets/134997977/93df44ce-6d37-4e8e-a46b-9d1c9ccda7e3)

and then summing them together via simple addition in python I produced this sum wave:
![download](https://github.com/wa07trai/Phys250/assets/134997977/ffc97c87-8311-4f84-ae4e-6ed953da0d72)

## Part 2 Fourier Transform of Summed Wave

The following code takes the sum wave, performs a Fourier Transform on it (via the fft function), and then converts the code into a usable output for plotting.

The behavior of the code is that the "n" variable takes the length of the array at a discrete time interval, or in this case, however long the domain of the input wave is.

'''ruby
Y=fft(y)

n=len(t)

power = np.abs(Y[0:int(n/2)])/(n/2+1)# the power                      
# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df
'''ruby

# create a figure showing power versus frequency
plt.plot(frequency, power, 'bo', markersize=10)


# label the axes
plt.xlabel('Frequency (Hz)')
plt.ylabel('Power (W)')
# add a grid using plt.grid()
plt.grid()

period= 1/frequency
'''

With the input of our summed wave we get the following plot for our Fourier Transform:
![download](https://github.com/wa07trai/Phys250/assets/134997977/3238dbea-a7f9-4a67-84a1-eedf04485243)

... and from this plot we can clearly identify three distinct frequencies based on the amplitude spike near the lower portion of the domain which are contributing to the form of this wave, these are approximately, 2Hz, 1Hz, and 0Hz.

These frequencies are related to the frequencies of the amplitudes that were used to create the sum wave directly.

The Fourier coefficients relates directly to the amplitude that was used in the individual waves, as we can see that the Fourier coefficients are equal to 1, .75, and.5, which were all used in the general form.

## Part 3 Periodicity in Sunspots

First we read in the data from a text file, then extracted the columns we intended to use for our plot of the number of sunspots per month.

![download](https://github.com/wa07trai/Phys250/assets/134997977/1cf5470f-70a0-427a-a9fc-2647886e2f06)

As before, we will preform a Fourier Transform on this data, using the same code from Part 2 

We will then change the frequency and convert it to period in terms of years instead by taking the inverse and then dividing by 12.

The following plot is then produced:
![download](https://github.com/wa07trai/Phys250/assets/134997977/dab94590-c0ed-4f4e-9720-f537b9427484)

From this we can clearly identify that the period for highest sunspot activity on the sun is about every 11 years, which matches the known value.

## Part 4 Square Waves from Cosine Functions

Using odd fundamentals harmonics for our cosine waves we can sum together 50 cosine waves which will add their amplitudes together to approximate the shape of a square wave, the more waves that are added the better the approximation.
The code for that is as follows:

'''ruby
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T
time=np.linspace(0,4*T,100)
sumy=np.zeros(len(time))
for i in range(1,50,2):
  y=a0*np.sin(i*w0*time)/i
  sumy += y
  plt.plot(time,sumy)
'''

It simply sets up the period, value for angular frequency and then adds together and odd number of sine waves with a step value of 2 in a "for" loop which starts at 1.
 
![download](https://github.com/wa07trai/Phys250/assets/134997977/4b0871c3-f072-4428-8c7d-785c9ccf5167)

## Part 5 Analyzing Sound of Musical Instruments

This next section highlights the reason why different types of instruments produce a different sound while playing the same note.  

First read in the data, then using the code for the Fourier Transform.


 


