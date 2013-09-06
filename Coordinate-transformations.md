To ensure maintainability, please use the following convention when creating coordinate transformations for SlicerIGT systems:
https://www.assembla.com/spaces/plus/wiki/Transformation_matrix_definition

All transformation should be named following the SOURCE-To-DESTINATION pattern, where SOURCE and DESTINATION are coordinate systems. The following coordinate systems are commonly used in SlicerIGT systems (all coordinate systems are right-handed):

**Stylus** Pointing device or needle. Origin is at the center of the position sensor attached to the tool. Axis directions are not defined.

**StylusTip** Tip of a pointing device or needle. Origin is at the tip of the tool. Axis directions are not defined.

**RAS** Anatomical coordinate system. When a primary volumetric image (CT or MRI) is used in a system, the origin is defined as the origin of the primary volumetric image. First axis points to the right hand side of the patient. Second axis points to the anterior direction of the patient.