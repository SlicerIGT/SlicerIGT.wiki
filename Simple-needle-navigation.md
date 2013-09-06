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
