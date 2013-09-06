This example shows how to use an Ascension trakSTAR tracker for needle navigation in 3D Slicer. With little modifications the same method can be used for all hardware that PLUS supports.

This workflow can be used among other procedures for:
* CT/MRI-guided biopsy in various organs
* CT/MRI-guided tissue ablation

To show flexibility, we assume two computers in this tutorial, the "tracker PC" and the "Slicer PC". The two computers can of course be the same, when OpenIGTLink communication is on localhost address. Most manufacturers only provide tracker drivers for Windows operating system, therefore the tracker PC is with Windows OS. 

**Step 1. Install the tracker driver on the tracker PC.**

**Step 2. Download and install PLUS on the tracker PC.**

You can download a pre-compiled PLUS package from this address: https://www.assembla.com/spaces/plus/wiki/Downloads

**Step 3. Create a PLUS config file for your specific hardware setup.**

* Define a Device of the Ascension3DG type with two Tools with ID "Reference" and "Needle".
* Add a _PlusOpenIGTLinkServer_ to the config file and set up the following transforms to be sent: NeedleTipToReference and NeedleTipToRAS.
* Add the following transformations to the _CoordinateDefinitions_ part of the config file: NeedleTipToNeedle and ReferenceToRAS.

**Step 4. Install the SlicerIGT extension for Slicer.**

* Install and run 3D Slicer.
* Install the SlicerIGT extension from the extension manager.

**Step 5. Establish connection between PLUS and 3D Slicer.**

* Create an OpenIGTLink connection in the OpenIGTLinkIF module.

**Step 5. Compute needle tip calibration.**

* Use the IGT/PivotCalibration module.

**Step 6. Compute Reference-to-RAS calibration.**

* Load the CT/MRI volume.
* Create a fiducial list and mark surface landmarks for registration in the RAS coordinate system by clicking on the loaded CT/MRI.
* Collect surface landmarks for registration in the Reference coordinate system using the CollectFiducials module.
* Compute ReferenceToRAS transformation using the Fiducial Registration module.
* Send the ReferenceToRAS transformation to PLUS using the PlusRemote module.