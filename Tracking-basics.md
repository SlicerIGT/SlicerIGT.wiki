This example shows how to use an Ascension trakSTAR tracker for navigation in 3D Slicer.
With little modifications the same method can be used for all hardware that PLUS supports.

To show flexibility, we use two computers in this tutorial, the "tracker PC" and the "Slicer PC". Most hardware manufacturers only provide drivers for Windows operating system, therefore the tracker PC is with Windows OS. The two computers can of course be the same, and OpenIGTLink communication can be on localhost address.

**Step 1. Install the tracker driver on the tracker PC.**

**Step 2. Download and install PLUS on the tracker PC.**

You can download a pre-compiled PLUS package from this address: https://www.assembla.com/spaces/plus/wiki/Downloads

**Step 3. Create a PLUS config file for your specific hardware setup.**

There are many examples for config files in the PLUS source code repository:
https://www.assembla.com/code/plus/subversion/nodes/2963/trunk/PlusLib/data/ConfigFiles

**Step 4. Install 3D Slicer and the SlicerIGT extension.**

* Install and run 3D Slicer on the Slicer PC.
* Install the SlicerIGT extension from the extension manager of 3D Slicer.
