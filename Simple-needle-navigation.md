This example shows how to use an Ascension trakSTAR tracker for needle navigation in 3D Slicer. With little modifications the same method can be used for all hardware that PLUS supports.

This workflow can be used among other procedures for:
* CT/MRI-guided biopsy in various organs
* CT/MRI-guided tissue ablation

**Step 1. Create a PLUS config file.**

* Define a Device of the Ascension3DG type with two Tools with ID "Reference" and "Needle".
* Add a _PlusOpenIGTLinkServer_ to the config file and set up the following transforms to be sent: NeedleTipToReference and NeedleTipToRAS.
* Add the following transformations to the _CoordinateDefinitions_ part of the config file: NeedleTipToNeedle and ReferenceToRAS.

**Step 2. Establish connection between PLUS and 3D Slicer.**

* Create an OpenIGTLink connection in the OpenIGTLinkIF module.

**Step 3. Compute needle tip calibration.**

* Use the IGT/PivotCalibration module.

**Step 4. Compute Reference-to-RAS calibration.**

* Load the CT/MRI volume.
* Create a fiducial list and mark surface landmarks for registration in the RAS coordinate system by clicking on the loaded CT/MRI.
* Collect surface landmarks for registration in the Reference coordinate system using the CollectFiducials module.
* Compute ReferenceToRAS transformation using the Fiducial Registration module.
* Send the ReferenceToRAS transformation to PLUS using the PlusRemote module.