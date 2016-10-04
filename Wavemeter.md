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
The channel readings window can undocked, moved around and resized on will, making it easy to get large visible numbers.
The toolbar is used to choose what channels to display readings from. As seen on the image to the right.[[https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/Readings%20Sidebar.png|float|align=right]]
Which is all good and fine and nicely shows thinhgs
# Debugging
- If the wavemeter only displays random values that have nothing to do with the channel inputs, check one of the first lines in the code and ensure that `debug = False`
- Not all the settings are saved and restored perfectly (unsure why, not much time has been spent debugging this)


