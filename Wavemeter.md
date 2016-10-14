# Requirements
## Python
Python 2.7 is required together with the following packages
- PyQt4
- PyQtGraph
- numpy
- pylabrad

## Others
- The original wavemeter software supplied by High Finesse must be installed and running
- The original wavemeter software must be running, set to switched mode, and the channels must be in use

# How to use
The Wavemeter software uses the "wlmData.dll" to grab the numbers directly from the original wavemeter software
This means if the original software is stopped, or no longer set to switched mode, the wavemeterwidget will continuously read an old number.

The wavemeterwidget is started by launching python, or by calling `python wavemeterwidget.py` from a terminal.

The first time you start the widget, or if no settings file exists, the program will look like this:
[[https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/First%20launch.png]]

The buttons on the right are pretty self explanatory:
- `Start`: Starts the polling of data
- `Stop`: Stops the polling of data and updating of the PID control signal. The last value will be held
- `Config`: Opens and loses the settings window
- `Reset All`: Resets all data on the graphs - does not interrupt the PID loop, or delete already logged data
- `Reset Warning`: Clears the warnings
- `Autoscale Time`: Autoscales the x-axis (time) of all plots
The middle text field is for displaying warnings and the leftmost space is occupied with the channel readings.

## Readings panel
<img align="right" src="https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/Readings%20Sidebar.png" height="300" width="300">
The channel readings window can undocked, moved around and resized on will, making it easy to get large visible numbers.
The toolbar is used to choose what channels to display readings from.
Each channel displays the following information:
- The reading - The largest number which automatically resizes to fill the size of the window. It is always in angular frequency
- Channel name - The name of the channel. This can be changed by left clicking on the name.
- Exposure time - the exposure time of each individual channel (in ms as the unit indicates).
- The amplitude of the signal - the two percentage values display the amplitude of the signal on the wavemeter on exposure 1 and 2 respectively. By doubleclicking a bar graph appears, which can be used to tune fiber coupling to the wavemeter from afar.

## Graph panel
<img align="right" src="https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/Main%20Window.png" height="400" width="272">
The Main window contains the graphing section, which is filled with graphs when they are selected from the settings (see more below).
Each channel can display a frequency graph, a regulation signal graph, both and none. This is all configurable from the config window.
Each channel is divided by a splitter, which allows individual control of the height of each channels graphs. They automatically span the entire width, and the relative size of the frequency graph and the signal graph for each individual channel cannot be adjusted.
The axis scaling can be auto sized to display the entire data by pressing the small `A` that appears in the bottom left corner of a graph when the mouse is hovering it. Furthermore, if only the xaxis is to be scaled, the button `Autoscale Times` can be pressed.
Numerous options native to pyqtgraph appear when right clicking a graph.

### Technical
The graphs display two lines, and these represent the highest and lowest value registered since the last plot update. Since the plot update is typically slower than the readings update, the graph only registers the maximum and minimum value. This minimizes the amount of data saved, but ensures that any spikes are faithfully represented.
The resolution is determined by the plot update rate found in the config window. The buffer can store 10.000 values at the plot update rate resolution. After 10.000 values have been recorded, the oldest 5.000 values are compressed to 100 points and saved in a seperate long-term buffer. With a plot update rate of 1 second, this gives between 1.5 and 3 hours of high resolution data. This is done to minimize the drawing time and ensure a fast response from the widget.


## Config window
When the config button is pressed, a window appears. This window contains all the configurations of the widget, and contains two tabs. One for the general plotting and monitoring, and one for the regulation
### General settings
<img align="right" src="https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/Settings%20General.png" height="300" width="200">
The general settings tab contains plot and logging options.
- `Update speed` specifies the rate at which the wavemeter is polled for data. This affects the update rate of the readings.
- `Plot speed` specifies the rate at which data is plotted. The data plotted is the maximum and minimum data from all the updates between two plotting moments.
- `Start Logging` When the start logging button is pressed, a csv file is created with a timestamp and any extra names inputted into the field next to the button. This file saves the values at the same rate as the plot speed. But instead of saving minimum and maximum, it saves the average and the deviation of the frequency (and/or the regulation sigal) between two plotting moments. The logging of a channel only takes place if the checkbox marked `Log` for the channel is checked.

Furthermore each channel has a small panel with a bunch of settings. The Log checkbox decides if a channel should be logged or not. The checkboxes marked `Freq` and `Sig` determine what graphs to plot for each channel, and the min,max fields specify the warning limits, that can be activated with the checkbox to the far right.
If limits are activated, they are drawn on the graph as dashed lines as seen below.
<img align="center" src="https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/Limits.png">

### Regulation settings
<img align="right" src="https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/Settings%20Regulation.png" height="500" width="250">
The regulation settings tab contains all the PID controls for each channel.
The big button indicates if the PID regulation is active or not. When turned off, the integrator and regulation signal is automatically set to 0, regardless of the last used value.
The PID controls are straight forward:
- `Target Value`, `P`, `I`, `D` are self explanatory settings. The PID control in the straightforward discrete way:

<img align="center" src="http://mathurl.com/hvbokz2.png">

Where the time constant is pulled into the `P`,`I` and `D` constants. This of course means the values should change if different exposure times are set (as this changes the update rate, and hence the time constants). But as the system is normally not very picky, the values can normally be set to be useable over a range of exposure times (8-50 ms).
- `Output` designates the output channel of the DDS board. To avoid confusion it is recommended (but not necessary) that the output channel corresponds to the wavemeter channel number.
- `Sensitivity` The sensitivity indicates how the conversion factor between the error signal in frequency, and the regulation signal in volts.
- `Polarity` - the polarity specifies if the output voltage should be multiplied by 1 or -1 for `pos` and `neg` respectively. This depends on the electronic circuit on the recieving side of the regulation signal.
- `Step limit` The step limit is used in combination with the sensitivity to limit large changes in the output regulation signal, to prevet glitches from throwing the laser off frequency. OBS CURRENTLY NOT WORKING

# Warnings
<img align="right" src="https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/Warning%20Main%20Window.png" height="300" width="300">
If limits are activated, warnings will  be displayed if the signals go beyond the limits.
When a warning goes off, a warning message will be written into the log window, the graph will turn red and the readings will turn red.
To reset the warning, press the `Reset Warning` button.
The warnings will be activated in the readings box, even if the graph is not displayed.

# Technical stuff
- The wavemeter widget polls the wavemeter for data, sometimes faster than the wavemeter can update it. This will result in an old number, leading to repeated readings of the same wavelength. This is automatically checked, and the reading is ignored if it is identical to the previous one. This is to prevet PID loops from running wild due to long exposure times.
- The integrator and regulation signal output is set to zero when the regulation is turned off.

# Debugging
- If the wavemeter only displays random values that have nothing to do with the channel inputs, check one of the first lines in the code and ensure that `debug = False`
- The long term buffer is not limited yet, leading to potential memory leaks and slow down if the wavemeter runs and plots for an extended period of time (a couple of days continiously)

