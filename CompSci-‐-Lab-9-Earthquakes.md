In this lab we plotted positions of earthquakes using a scatter plot, calculated the magnitude of various earthquakes with a histogram, we analyzed seismic wave data by checking the frequency spectrum, while also using the Nyquist frequency for a Fourier Transform. 

## Goals

## Part 0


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
![download](https://github.com/wa07trai/Phys250/assets/134997977/e1d31d32-783b-438c-a739-a4cfaad3cb6d)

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

![download](https://github.com/wa07trai/Phys250/assets/134997977/e0eb0920-f455-40c9-9e88-f182d20e12a3)

The following is the Fourier transform of the data, which will read in the signal and decompose it into individual frequencies, so we can better understand the sum wave of the original signal.

![download](https://github.com/wa07trai/Phys250/assets/134997977/46d205a4-5c4e-4582-bd51-e9ea39c1d1f4)

Across all these plots I noted that the max amplitude was consistently peaking at .5Hz, and likewise there were large amplitudes for frequencies up to ~.75 Hz. While the frequencies are not exactly identical for displacement, velocity, and acceleration, they share very similar features and have large amplitude spikes in the same general regions.

When converting the range of frequencies into a range of periods, via the equation $$f=\frac{1}{T}$$, in doing so we see that the period is equal to 2 seconds.

![download](https://github.com/wa07trai/Phys250/assets/134997977/e3ca900a-5c33-4d1c-8190-f7fae800fb87)

This plot is the same as the prior three plots for acceleration, velocity, and displacement, but using a Nyquist frequency domain instead.

![download](https://github.com/wa07trai/Phys250/assets/134997977/5c9b6b9a-022a-476c-a3ef-2110a951f522)


## Part 3 Recommended Changes to Constructing Buildings
Based on this, what size buildings would resonate if another similar earthquake struck near Mexico City?

What changes, if any, would you recommend to the building code regarding the construction of new multistory buildings? Justify your response.

## Part 4 Summary of Results
provide context - why are we analyzing the seismic data from the Mexico City earthquake?
summarize what you did, including the data that you used
summarize what you found
make recommendations for any adjustments to the builing code for Mexico City and the surrounding area


