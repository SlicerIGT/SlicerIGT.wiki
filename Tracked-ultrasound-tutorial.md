How to add a tracked ultrasound image to your Slicer 3D viewer.

# Prerequisites
1. Slicer version built later than 2013 January.
1. SlicerIGT extension installed (from Slicer Extension Manager).
1. [[Ultrasound image to probe calibration]] is completed

# Tutorial
1. Start streaming a tracked image to Slicer through OpenIGTLink. You can do this with [PlusServer](https://www.assembla.com/spaces/plus/wiki/PlusServer) or another similar application.
1. Let a Slicer layout that displays 2D viewers (e.g. Four-up layout).
1. Set the incoming tracked image in a 2D viewer.
1. Switch to the IGT/VolumeResliceDriver module.
1. Set the incoming tracked image as the driver for the corresponding 2D viewer (colors should match).
1. Find the appropriate mode from the Mode list that keeps your full tracked image in the 2D viewer. You need to try different Mode settings for your specific image orientation.
1. Visualize the 2D viewer in the 3D viewer by activating the "eye" icon in the header of the 2D viewer.

