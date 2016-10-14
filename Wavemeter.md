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


<img align="right" src="https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/Readings%20Sidebar.png" width="200" height = "400">
## Readings panel
The channel readings window can undocked, moved around and resized on will, making it easy to get large visible numbers.
The toolbar is used to choose what channels to display readings from.
Each channel displays the following information:
- The reading - The largest number which automatically resizes to fill the size of the window. It is always in angular frequency
- Channel name - The name of the channel. This can be changed by left clicking on the name.
- Exposure time - the exposure time of each individual channel (in ms as the unit indicates).
- The amplitude of the signal - the two percentage values display the amplitude of the signal on the wavemeter on exposure 1 and 2 respectively. By doubleclicking a bar graph appears, which can be used to tune fiber coupling to the wavemeter from afar.


# Technical stuff
- The wavemeter widget polls the wavemeter for data, sometimes faster than the wavemeter can update it. This will result in an old number, leading to repeated readings of the same wavelength. This is automatically checked, and the reading is ignored if it is identical to the previous one. This is to prevet PID loops from running wild due to long exposure times.
- The integrator and regulation signal output is set to zero when the regulation is turned off.
# Debugging
- If the wavemeter only displays random values that have nothing to do with the channel inputs, check one of the first lines in the code and ensure that `debug = False`

