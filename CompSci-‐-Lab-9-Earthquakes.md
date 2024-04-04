In this lab we plotted positions of earthquakes using a scatter plot, calculated the magnitude of various earthquakes with a histogram, we analyzed seismic wave data by checking the frequency spectrum, while also using the Nyquist frequency for a Fourier Transform. 

## Goals

## Part 1

## Part 2
Plotting various components vs time. After reading in the data from the text file I plotted the displacement, velocity, and acceleration vs time to form a better understanding of the motion of the earthquakes.   
![download](https://github.com/wa07trai/Phys250/assets/134997977/d577ac81-9147-4a97-8601-85fd669fd21e)
Using this data I then performed a Fourier Transform to determine the frequency spectrum of the data, that produced the following plots using the following code

```ruby
from numpy import fft

accelerationf=np.fft.rfft(acceleration)
velf=np.fft.rfft(vel)
displf=np.fft.rfft(displ)

rYa = fft.rfft(SeismicWaves['accel'])

N = len(SeismicWaves['time'])
dt = SeismicWaves['time'][1]-SeismicWaves['time'][0]
fsampling = 1/dt
frequency = np.fft.rfftfreq(len(SeismicWaves),d=1/fsampling)

plt.subplot(3,1,1)
plt.plot(frequency,accelerationf)

plt.subplot(3,1,2)
plt.plot(frequency,velf)

plt.subplot(3,1,3)
plt.plot(frequency,displf)

NyquistFreq=frequency[0:N//2+1]
```

From these plots we can see that the frequency is at its maximum amplitude around .5Hz, and this is shared across all three of the graphs.
![download](https://github.com/wa07trai/Phys250/assets/134997977/9eb821a4-e122-45fd-952c-2534fb51c326)


![download](https://github.com/wa07trai/Phys250/assets/134997977/d7f579e5-aa3f-4b52-b896-0d8b48a07c05)

## Part 3 Recommended Changes to Constructing Buildings

The following equations relate resonant frequency with the number of stories in a building:
$$f_0 = \frac{10}{N_{stories}}$$
or alternatively,
$$T_0 = 0.1 N_{stories}$$

When a building begins to oscillate at its resonant frequency it produces oscillations of large amplitudes, which causes significant structural damage and possibly collapse.




