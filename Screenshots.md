Eidolon provides the facility for generating screenshots from the main window, secondary windows, or the whole UI as single shots or as time series.
The menu item **File -> Take Screenshot(s)** prompts the user to choose a filename (which is an initial template name for time series) and then presents this window:

[[screenshot.png]]


#### Source
The dropdown list allows the user to choose which rendering component the screenshots are sourced from.
The default is the main 3D view but other options include 2D views and the whole UI window (although how well this renders varies by platform).

If **Transparent Background** is selected then the output images will be rendered with the background colour replaced by transparent values if the selected file format permits transparency (eg. 32-bit png).