This example shows how to use an Ascension trakSTAR tracker for needle navigation in 3D Slicer. With little modifications the same method can be used for all hardware that PLUS supports.

This workflow can be used among other procedures for:
* CT/MRI-guided biopsy in various organs
* CT/MRI-guided tissue ablation

To show flexibility, we use two computers in this tutorial, the "tracker PC" and the "Slicer PC". Most hardware manufacturers only provide drivers for Windows operating system, therefore the tracker PC is with Windows OS. The two computers can of course be the same, and OpenIGTLink communication can be on localhost address.

Install the tracker driver on the tracker PC.

Download and install PLUS on the tracker PC: https://www.assembla.com/spaces/plus/wiki/Downloads

Create a PLUS config file for your specific hardware setup. In this example we use a reference position sensor and a needle position sensor.