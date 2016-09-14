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

The wavemeterwidget is started by launching python, or by calling 'python wavemeterwidget.py' from a terminal.


# Debugging
- If the wavemeter only displays random values that have nothing to do with the channel inputs, check one of the first lines in the code. The flag 'debug' must be set to 'False'


