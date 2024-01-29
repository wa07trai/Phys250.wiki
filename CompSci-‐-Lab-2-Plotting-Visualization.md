## Overview
In this lab we used various plotting methods including histograms, 3D plots, scatterplots, and circular plots for functions of sin and cos. Additionally, we practiced importing data and reading in data using columns and rows

## Functions Used

```!wget```
Reads in txt file for data
`np.loadtxt()`
loads in the text, should be assigned to a variable

`plt.text(6000,15,s='White Dwarfs',
    horizontalalignment='left',
    verticalalignment='bottom')`

This positions a label that is aligned in the bottom left corner of the plot

`myimage = image.imread("Siena_Obs_3.jpg")`

`plt.imshow(myimage)`


`plt.ylim(-10,10)`
useful for increasing the "zoom" on a plot

```plt.figure()
plt.subplot(2,2,1)
plt.plot(x,y)`

`plt.subplot(2,2,2)
plt.plot(x,y2)`

`plt.subplot(2,2,3)
plt.plot(x,y3)
plt.ylim(-10,10)`

`plt.subplot(2,2,4)
plt.plot(x,y)
plt.plot(x,y2)
plt.plot(x,y3)
plt.ylim(-10,10)```

This is how you do a subplot

## Pictures
![download (2)](https://github.com/wa07trai/Phys250/assets/134997977/16a90d5d-82fc-4a54-a862-6ea8cafe0c79)
![download (1)](https://github.com/wa07trai/Phys250/assets/134997977/2ad70439-d6a7-4935-88e3-7f06f86c7563)
![download](https://github.com/wa07trai/Phys250/assets/134997977/9c46fb52-2027-4f5b-ba23-2274817fb3a3)

