This page summarizes clinical workflows that are (should be) supported by the SlicerIGT extensions.

### Tracked needle navigation using CT/MRI ("Reference-to-RAS registration").
1. Import CT/MRI volume to Slicer using **DICOM Import** module.
1. Define fiducial points on CT/MRI (RASFiducials) using **Annotations** module and Annotations mouse tool.
1. Define fiducial points in tracking reference coordinate system (ReferenceFiducials) using **Collect Fiducials** module.
1. Comput ReferenceToRAS registration transform using **Fiducial Registration** module.
1. Apply ReferenceToRAS transform in tracker interface software, or in the transform hierarchy of Slicer.

### Real-time tracked ultrasound fusion with preoperative CT/MRI ("Live ultrasound display").
1. Perform _Reference-to-RAS registration_.
1. Apply Reference-to-RAS in ultrasound tracking so ultrasound images are received in Slicer in RAS.
1. Use **Volume Reslice Driver** module for real-time tracking of US image.

### Use tracke ultrasound snapshots for needle navigation.
1. Perform _Live ultrasound display_.
1. Use **Tracked ultrasound snaphots** module to create snapshots.
1. Use **Data** or **Models** modules to rename/delete snapshots.

### Record tracked tool trajectories for offline motion analysis.
1. Use **Transform Recorder** module to record trajectories and save them to XML files.
1. Use **Perk Evaluator** module to replay trajectories and compute motion economy metrics.