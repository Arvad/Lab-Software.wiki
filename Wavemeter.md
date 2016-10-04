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
![On first launch](https://github.com/Arvad/Lab-Software/blob/master/Wiki/Images/Wavemeter/First%20launch.png)
The wavemeterwidget is started by launching python, or by calling `python wavemeterwidget.py` from a terminal.

The first time you start the widget, the program will look like this:



# Debugging
- If the wavemeter only displays random values that have nothing to do with the channel inputs, check one of the first lines in the code and ensure that `debug = False`
- Not all the settings are saved and restored perfectly (unsure why, not much time has been spent debugging this)


