In this lab we plotted positions of earthquakes using a scatter plot, calculated the magnitude of various earthquakes with a histogram, we analyzed seismic wave data by checking the frequency spectrum, while also using the Nyquist frequency for a Fourier Transform. 

## Goals

Plotting various components vs time. After reading in the data from the text file I plotted the displacement, velocity, and acceleration vs time to form a better understanding of the motion of the earthquakes.   
![download](https://github.com/wa07trai/Phys250/assets/134997977/d577ac81-9147-4a97-8601-85fd669fd21e)
Using this data I then performed a Fourier Transform to determine the frequency spectrum of the data, that produced the following plots using the following code

```ruby
# your code to calculate fft here
from numpy import fft

accelerationf=np.fft.rfft(acceleration)
velf=np.fft.rfft(vel)
displf=np.fft.rfft(displ)

rYa = fft.rfft(SeismicWaves['accel'])

N = len(SeismicWaves['time'])
dt = SeismicWaves['time'][1]-SeismicWaves['time'][0]
fsampling = 1/dt
frequency = np.fft.rfftfreq(len(SeismicWaves),d=1/fsampling)

#frequency = np.fft.rfftfreq(len(SeismicWaves),d=1/df)

plt.subplot(3,1,1)
plt.plot(frequency,accelerationf)

plt.subplot(3,1,2)
plt.plot(frequency,velf)

plt.subplot(3,1,3)
plt.plot(frequency,displf)

NyquistFreq=frequency[0:N//2+1]

```