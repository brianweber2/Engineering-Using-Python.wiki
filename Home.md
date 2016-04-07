# Welcome to the Engineering-Using-Python wiki!
This is a collection of Python scripts I have written to automate processes and visualize data more effectively. I have created separate pages for each folder in this repository, describing what each script does and the output you should see.

## polar_plot.py
The following libraries are utilized in this script:

1. numpy -> used to read in the data, convert degrees to radians (since this is the unit the polar plot function takes), create an array of 1s, create arrays and generate ranges into arrays.

2. matplotlib.pyplot -> used to create a figure instance, plot the data on a polar plot and format the plot area.

3. matplotlib.ticker -> used to configure tick locating and formatting.

## Input
The input should ask you what the limiting significant wave height and wind speed are. For the sake of this example, use the following:

Significant wave height: 2.5

Wind Speed: 15.44

## Output
The output should provide you with 4 plots that look like the following below:

![Plot 1](https://github.com/brianweber2/Engineering-Using-Python/blob/master/Dynamic%20Positioning/Jascon%2018%20Heading%20vs%20Hs%20(Dry%20Pipeline)%20-%20Upper%20Bound%20Environment.png)
![Plot 2](https://github.com/brianweber2/Engineering-Using-Python/blob/master/Dynamic%20Positioning/Jascon%2018%20Heading%20vs%20Hs%20(Flooded%20Pipeline)%20-%20Upper%20Bound%20Environment.png)
![Plot 3](https://github.com/brianweber2/Engineering-Using-Python/blob/master/Dynamic%20Positioning/Jascon%2018%20Heading%20vs%20Vw%20(Dry%20Pipeline)%20-%20Upper%20Bound%20Environment.png)
![Plot 4](https://github.com/brianweber2/Engineering-Using-Python/blob/master/Dynamic%20Positioning/Jascon%2018%20Heading%20vs%20Vw%20(Flooded%20Pipeline)%20-%20Upper%20Bound%20Environment.png)