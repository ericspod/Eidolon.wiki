# Cardiac Motion Plugin (formerly Image Alignment Plugin)


This is the general information and user guide for the cardiac image alignment/motion tracking plugin which provides the UI interface for employing IRTK tool set. 
The interface for the functionality provided by this plugin is accessed through the **Cardiac Motion** project type, previously called the **Image Align** type. 
By loading image and mesh data into such a project, the interface provides the functionality to align short stack images, rigidly register one image set to another, initiate a motion tracking operation and apply the results to images and meshes, and analyze meshes for certain bio-indicators.

## Creating a Project

All the functionality is accessed through a project which will have it's own storage directory on your file system for image data, tracking results, and other data items. 
A project is created through the menu path **File -> New Project -> Cardiac Motion Project**. 
You will then be prompted to provide a project name, choose something descriptive for the data you will import. 
Next you will choose a directory into which the project's directory will be placed.

Once this is done the project object will appear in the Scene Object list as well as a report card object which will contain collected information and results. 
Clicking on the project will show the project's panel. 
This will display the project name and location, the ''Save'' button, and a list of objects (initially empty) which are treated as members of the project; these are accessible to the project's functions and will be loaded with the project in the future. 
The  ''Save'' button should be used on occasion to save project changes, note however that created data files are not lost if changes are not saved nor automatically deleted if removed from the project. 

A project can be opened again by selecting **File -> Open Project** from the menu and selecting the project's directory. 
The name of the project, the name of its directory and loading script/config file will all be the same.

## Project Functionality

The project's functionality is divided up into a series of drawers below the object list.

### Import 

[[import.png]]

This first drawer provides functions for loading and converting Dicom data, NIfTI image files, and !MetaImage files. Three different routes for importing Dicom data are provided since different types of series require different treatment:

 * The **CINE** option is for loading motion 2D or 3D series, this does not alter parameters when doing so. Multiple CINE series can be loaded at once by selecting multiple series names.

 * The **Morphology** option is for loading the morphology series and by default adds 40ms to the image timings since the scan time is assumed to be in the 80ms range and so adding half that represents a closer approximation of the time point the cardiac sequence the scan captures. This time can be changed at import time in the series select dialog.

 * The **3D Tag** option is for loading the 3D tag sequence which should contain 6 separate data sequences: both a magnitude and a phase scan in each of the X, Y, and Z orientations. The routine assumes the first half of the series is the magnitude images, it will extract these and combine them into one CINE sequence (the marshmallow volume) called ''tagged3d'' and another which is been smoothed called ''detag3d''. The timings for this sequence are by default shifted into prospective timing; this checkbox can be unchecked at import time. 
 
 * The **ParRec Mag/Phase Flow** is for loading 2 part ParRec flow images. 

In all cases the imported data is stored as NIfTI files in the project directory. 

The **Other** category is for loading image and mesh data which is not modified/processed and is copied into the project directory:

 * **NIfTI Stack**: Loads an image series and copies the file into the directory.
 * **MetaImage Stack**: Load an image series and saves it as a NIfTI file into the directory.
 * **VTK Mesh**: Load a VTK Unstructured Grid or Poly mesh and save it as a CHeart mesh into the directory.
 * **CHeart Static Mesh**: Load a CHeart mesh with only one timestep of data and copy the files into the directory. 
 * If selected, the **Save Meshes as CHeart** causes loaded meshes to be converted to CHeart format in the project, otherwise they are converted to VTK format.

### Alignment/Registration

[[alignreg.png]]

This drawer provides the functions for aligning a short axis CINE series and rigidly registering images.

 * **Short Axis Align** will align the images of the short axis CINE series to account for patient movement, and rigidly register it to a template image. This form uses the following fields:
  * **Template Image** is usually the morphology series (optional, if left as "None" then rigid registration is not done as the last step)
  * **Short Axis** is the short axis CINE series
  * **Segmentation** is the binary segmentation image series or segmentation object

 Select a template image (or leave as None) and a short axis image from the lists (which will only contain project members). 

 The short axis must now be segmented. This is done internally using Eidolon's segmentation module as described at [SegmentView](https://github.com/ericspod/Eidolon/wiki/SegmentView):

  1. Click **Create Segmentation Object** which will create the object associated with the short axis image. 
  2. Open this object's segmentation dialog and define contours for the inner and outer surfaces of the left ventricle below the valve planes, and place landmarks. Make sure the time slider is set to the beginning of the time frame so that you're segmenting the first frame of the short axis.
  3. Click **Save** at regular intervals so your work isn't lost.
  4. Select the segmentation object in the **Segmentation** list.

 Once your segmentation is defined, click **Align Image Stack** to perform the alignment procedure. This will produce two image series and a segmentation object:

  * Aligned short stack. The individual image planes of this series will have been moved around to correct for movement, and is then aligned to the template image if this was provided. This series has the full set of timesteps as present in the original, and not just those in the time-registered image.

  * Aligned segmentation image. This is an image defined from the internal segmentation object or the external segmentation image which has been corrected in the same manner as the short stack series.

  * A segmentation object derived from the aligned segmentation image. This should represent a corrected series of contours which can be manually adjusted and later used for mesh generation. 

* **Rigid Register** provides the functionality to register image series to others. 
The **Register Subject** is what images will be registered to, again typically this will be the morphology image. 
If no **Intermediate** is provided, then each selected images in the list below will be independently registered to the subject. 
If an **Intermediate** is selected, the transform to register this image series will be calculated but applied to each of the selected images instead. 
In either configuration new images series are generated. 

 The purpose of using the **Intermediate** is to determine the registration of one image series to another but then apply the registration to other images. 
 For example, registering the 3D tag sequence to the morphology to account for the problem with the "marshmallow" tagg3d series which doesn't have enough morphological features for IRTK to pick up. 
 The detag3d series does since it preserves a cup-like LV structure. 
 Select the detag3d series as the intermediate and select only the tagged3d series from the list and click **Register** to produced a tagged series which should be in the correct position over the morphology image.

### Motion Tracking 

[[motiontracking1.png]]

This drawer provides access to the motion tracking operation and the routine for applying deformation fields derived from motion tracking to images and meshes. 

* **Non-rigid Registration Motion Tracking** uses MIRTK or the GPU implementation of IRTK's nreg tool.
  * **Track Image** is the subject to track
  * **Mask Image** is an option ROI definition which helps the tracking to identify what is moving
  * **Tracking Name** is the name of the track operation applied to the directory where tracked data is stored
  * **Param File** is the MIRTK parameter file used to set tracking values
  * **GPU Nreg** when selected will use the GPU nreg implementation which is provided for Linux with CUDA only

* **Apply Tracking to Object** accepts a static image or a mesh and applies the deformation fields acquired from a tracking operation. This will produce a new CINE series or a time-dependent mesh. The **Object** is the input image or mesh,  and **Track Data** is the directory name containing the tracking data one wishes to use. Click **Apply** to create a new image series saved as a NIfTI, or a new time-dependent mesh saved as the same format as the **Object** mesh.

* **Motion Tracking (Legacy)** is the old way of tracking with IRTK. It allows a tracking job to be sent to the tracking server with these options:
  * **Tracked Image** is the subject to track
  * **Mask Image** is an option ROI definition which helps the tracking to identify what is moving
  * **Directory Name** is the name you can provide for the directory created to store the tracking results
  * **Adaptive** is magic so don't touch it
  * **Param File** is a text file of parameters, by leaving this alone one of two default files will be used (''patient1e6'' for tag images and ''patient1e4'' for anything else)
  * **Server Addr** is the ''host:port'' pair defining where the server should be found, for now only a local server can be used and so this should be left unchanged. 

 When these parameters are provided and **Start Motion Tracking** is clicked, a job is sent to an exist tracking server or a new instance is spawned if not is running. This server is an independent program from the Visualizer which manages running instances of the tracking program. Closing the Visualizer will not close the server, so the user is free to queue up multiple tracking jobs from different projects. The results of the tracking are placed in a subdirectory of the project directory.

 Running jobs are listed below these options when **Check Job Status** is clicked. The list is populated by asking the running server for information, if it isn't running the list will state this. A job can be killed by selecting it in the list and clicking **Kill Job**. The subdirectories for failed or killed jobs will not be deleted. 

### Analysis 

The plugin defines a set of analysis algorithms which can be applied to motion meshes of the LV to extract bioindicators and calculate fields. The four mesh types (myocardial, cavity, epi-, and endo-cardial surface) are used in specific analysis routines which are invoked from the UI in the **Analysis** pane as summarized here:

 * **AHA Average Displacement Analysis** calculates the movement of nodes of a mesh through its motion cycle and averages the values over the AHA regions as well as calculating per-node displacement fields. A myocardial mesh should be selected in the **Mesh** box and it's AHA region field in the **AHA** box. The result will be new fields for the mesh and a graph object plotting the per-region displacement over time.

 * **AHA Thickness Analysis** calculates the wall thickness of a myocardial motion mesh. A myocardial mesh should be selected in the **Mesh** box and it's AHA region field in the **AHA** box. The result will be new fields for the mesh and a graph object plotting the per-region wall thickness over time.

 * **Volume Analysis (SDI)** calculates the volume of each region of a cavity mesh and calculates the SDI index. This requires specifying a cavity mesh in the **Mesh** box, the field of the mesh dividing the volume into AHA-equivalent regions in the **Volume Field** box, and the heart rate of the subject in the **Heart Rate** box (which will be filled in if extracted from imported image data). The result is a plot of the per-region volumes over time.

 * **Torsion Analysis** measures the twisting of the LV through the cardiac cycle. A myocardial mesh should be selected in the **Mesh** box and it's AHA region field in the **AHA** box. The result is new fields for the mesh and a plot of twisting over time. 

 * **Squeeze Analysis** measures the amount of surface area reduction (squeeze) of a surface mesh over time. A surface mesh is specified in the **Mesh** box and its AHA field name in the **AHA Field** box. The result is a new field for the mesh and a plot of per-region squeeze over time.

 * **Strain Analysis (Meshwise)** calculates the strain the three principle directions for a myocardial mesh. A myocardial mesh should be selected in the **Mesh** box and it's AHA region field in the **AHA** box. The **Spacing** parameter defines how long the strain grid vectors are in the calculation. The result is a set of fields for the mesh and a set of plots for the different strain values over time.

 * **Strain Analysis (Gridwise)** calculates strain in a grid aligned with a given object. The **ROI object** box names an image used to calculate an area to define a mesh for, **Track Data** names the tracking directory to extract deformation information from, and the **Grid Size** defines the number of hexahedral sections the mesh will have in each dimension. The result is a new mesh storing the deformed grid and strain values.

 * **Kinetic Energy Calculation** calculates the total kinetic energy from the three given phase images which correspond to kinetic energy in the three axes. The values are only calculated where they correspond with non-zero values in the mask. The result is a plot of energy over time and the calculate energy sum image.

Most of these operations also fill in values into the report card object if this is present.

### Utilities 

These are a series of image manipulation utilities. 

 * **Create Isotropic Image Series** creates a new isotropic image series of the given voxel dimensions

 * **Resample Image** creates a new image series with the same topology as the template with values from the source interpolated into it.

 * **Extend Image** creates a new image series by extending the given one by the given number of voxels in each dimension.

 * **Image Boundbox Crop** crops the given image series by the bounding box of the object selected in the **Boundbox** box. The box is expanded by the given margins before cropping the image.

 * **Empty Space Crop** attempts to crop an image by removing the empty space (defined as the space filled with the image minimal value) to produce a cropped version of the original. 

 * **Timestep Extraction** creates a new image series by selecting out the image data at the selected timestep.

 * **Timestep Set** modifies an object's time scheme such that it starts at the given **Start Time** value and each step is separated by the **Timestep** value.

 * **Timestep Manipulation** does a number of possible things to the given image. It can make the timesteps prospective (ie. add half the average difference between timesteps to each timestep), invert the order of the image, or add a constant amount to each timestep.

 * **Reorder Multicycle Image** allows an image series to be reshuffled so that the timestep at **Start Time** becomes the first timestep and those timesteps before that time are placed at the end of the sequence. The time between steps is set as **Timestep** and is expected to be in milliseconds although that is only by convention.

 * **Motion Crop (Experimental)** uses fourier transforms to measure some notion of movement in a time-dependent image series and determine an XY crop box from that. The **Filter Size** parameter is the size of the square areas the fourier image is averaged within, and the **Threshold** is the minimum value of averaged squares included in the crop box. In general a larger filter size will increase the margins around the moving component of an image, a higher threshold will exclude more of the less intense motion signal and so decrease the margins. 

 * **Create Grid Mesh (Experimental)** creates a grid mesh (a regular hexahedral grid) coinciding with the space of the given image and having the given number of hexes in each dimension.
