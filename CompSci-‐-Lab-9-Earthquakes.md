In this lab we plotted positions of earthquakes using a scatter plot, calculated the magnitude of various earthquakes with a histogram, we analyzed seismic wave data by checking the frequency spectrum, while also using the Nyquist frequency for a Fourier Transform. 

## Goals

## Part 0
In this lab, we begin by defining concepts related to time-domain data. Time-domain data, represented as $$y(t)$$, represents the amplitude of displacement or intensity over time. This data is typically characterized by the number of points (N) and the time step $$\Delta t$$. Next, we consider frequency, identifying the maximum frequency $$f_{max}$$ as the inverse of the time step $$1/\Delta t$$. We also introduce the Nyquist frequency $$f_{Nyquist}$$, which represents the maximum measurable frequency and is calculated as half of $$f_{max}$$. By applying the Fourier transform using the fft function from the np.fft numpy module, we obtain a complex scalar of length N denoted as $$Y(f)$$. This value allows us to determine the amplitude of different frequency components.

## Part 1

In this section we need to read in data recorded for Earthquakes from 1984-1986. So use !wget, then with astropy.table we'll read in the data, print out the data to view the structure of it, then we'll assign variables longitude and latitude with their respective data arrays. In order to assign the data, rather than using column or row read-in, we'll just use the name at the top of each column

`latitude=equakes['latitude']`

Then using a scatter plot we'll plot the data and see a map of where all these earthquakes occurred, we can also use a feature of plt.scatter, which is assigning different sizes to each of the points according to their magnitude. 

`plt.scatter(longitude, latitude, s=equakes['mag'])`
Which produces this plot:
![download](https://github.com/wa07trai/Phys250/assets/134997977/ea8c3bfd-b6ae-44ec-a231-4ae1207566bb)

Next we want to graph the distribution of magnitudes, the best way to visualize this is using a histogram. First we need to create an array for the bins of the histogram, which will range from 2.0 - 8.5 in magnitude. Use np.arange to create this array. Then also use the logarithmic scale for the range since the number of earthquakes occurring throughout the time range are exceedingly large.
```
mybins = np.arange(2,9,0.5)
bins=mybins
plt.yscale('log')
plt.hist(equakes['mag'], color='black')
```
<img src="https://github.com/wa07trai/Phys250/assets/134997977/e1d31d32-783b-438c-a739-a4cfaad3cb6d" alt="download" width="300">

Also we can calculate how common earthquakes of magnitude 8.0 are in general, in comparison to all earthquakes above 2.5 magnitude

```
mag_greater_than = equakes['mag'] > 2.5
mag_equal_to = equakes['mag'] == 8

percentage = (sum(mag_equal_to) / sum(mag_greater_than)) * 100
```

This produces .01%, meaning it is rare for earthquakes of this magnitude to occur, but also there are a high number of earthquakes occurring around the world, so it's not an extremely rare occurrence.

## Part 2
Plotting various components vs time. After reading in the data from the text file I plotted the displacement, velocity, and acceleration vs time to form a better understanding of the motion of the earthquakes.   

For this graph, I noted an oscillation of approximately

<img src="https://github.com/wa07trai/Phys250/assets/134997977/e0eb0920-f455-40c9-9e88-f182d20e12a3" alt="download" width="300">

The following is the Fourier transform of the data, which will read in the signal and decompose it into individual frequencies, so we can better understand the sum wave of the original signal.

<img src="https://github.com/wa07trai/Phys250/assets/134997977/46d205a4-5c4e-4582-bd51-e9ea39c1d1f4" alt="download" width="300">

Across all these plots I noted that the max amplitude was consistently peaking at .5Hz, and likewise there were large amplitudes for frequencies up to ~.75 Hz. While the frequencies are not exactly identical for displacement, velocity, and acceleration, they share very similar features and have large amplitude spikes in the same general regions.

When converting the range of frequencies into a range of periods, via the equation $$f=\frac{1}{T}$$, in doing so we see that the period is equal to 2 seconds.

<img src="https://github.com/wa07trai/Phys250/assets/134997977/e3ca900a-5c33-4d1c-8190-f7fae800fb87" alt="download" width="300">

This plot is the same as the prior three plots for acceleration, velocity, and displacement, but using a Nyquist frequency domain instead.

<img src="https://github.com/wa07trai/Phys250/assets/134997977/5c9b6b9a-022a-476c-a3ef-2110a951f522" alt="download" width="300">


## Part 3 Recommended Changes to Constructing Buildings

The following is an equation the relates resonant frequency to the height/number of stories a building is.

$$f_0 = \frac{10}{N_{stories}}$$

This is useful because it tells us that for earthquakes with low frequencies as the largest amplitude, they will affect taller buildings. Likewise for earthquakes that have high amplitude, high frequencies they will effect smaller buildings. 

According to the data, the frequency spike for the Mexico City Earthquakes of 1985 is ~.5Hz, so therefore the size buildings this earthquake would affect according to the re-arranged equation $$N_{stories}= \frac{10}{f_0}$$ would be in the range of approximately 20 stories high.

In order to mitigate the risks of a disaster like this happening again, I would suggest adding reinforcing cross bars to the lower portion of the building, which reduces the main risk of swaying. I would also consider shock dampeners.

## Part 4 Summary of Results
In summary, we are analyzing the data from the 1985 Mexico City earthquake, along with general seismic activity because the Fourier transform technique is very well suited for analysis of seismic activity, we can break apart a wave into individual components, we can see similar frequency patterns across acceleration, velocity, and displacement, and determine, based on seismic data, with location and magnitudes, whether we should consider adding reinforcing structures to our buildings. Computationally, we read in data, visualized using a histogram, took a Fourier transform of the main earthquake that hit Mexico City, plotted acceleration, velocity, and displacement vs time and frequency, and used a relationship between frequency and number of stories in order to determine the height of the buildings the earthquake frequencies affected.


