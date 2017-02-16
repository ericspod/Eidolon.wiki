Eidolon provides the facility for generating screenshots from the main window, secondary windows, or the whole UI as **single shots** or as **time series**.
The menu item **File -> Take Screenshot(s)** prompts the user to choose a filename (which is an initial template name for time series) and then presents this window:

[[screenshot.png]]

#### Path
This give the chose filename to export the screenshot(s) to, and can be changed here or selected again through the dialog with the **Choose...** button.
Acceptable file formats include **png**, **jpg**, **tiff**, **bmp**, and **tga**. 

#### Source
The dropdown list allows the user to choose which rendering component the screenshots are sourced from.
The default is the main 3D view but other options include 2D views and the whole UI window (although how well this renders varies by platform).

If **Transparent Background** is selected then the output images will be rendered with the background colour replaced by transparent values if the selected file format permits transparency (eg. 32-bit png).

#### Resolution
This allows the user to specify the size of the output screenshot images.
By default this is set the current size of the selected source.
Changing the aspect ratio of the output will cause the renderer to adjust the window size of the internal camera it renders from, therefore this will not affect the aspect ratio of the drawn objects.

#### Timestep(s)
If time-dependent data is being rendered, Eidolon can render multiple images at set time intervals. 
With **Single Timestep** selected (which is the default), the current timestep is rendered into the file specified in **Path**. 
If **Multiple Timesteps** is selected, images are rendered from the **Start** time to the **End** time and stored in files numbered based on the filename specified in **Path**. 
The **Frames/s** state how many frames should be rendered per second, and **Timesteps/s** states how many data timesteps there are per second (ie. assuming timesteps are milliseconds, a value of 500 produces a half time playback). 
The total number of images will be stated given these parameters.
