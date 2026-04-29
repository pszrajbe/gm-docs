# SetZCalculationMode Method

### Description

The **SetZCalculationMode** method sets a mode that should be used while
processing Z values in methods of the **TopoFactory** object and all
generated objects (TopoSystem, etc).

### Syntax

object.**SetZCalculationMode(*mode, parameters*)**

### Elements

**object**

Required. The **TopoFactory** object.

**mode**

***I/O:*** Input ***R/O***: **** Required ***DataType***: ****
TopoZCalculationModeEnum\
***Description:*** Determines specific calculations for handling Z
values. It can take the following values (default value is
gmtpzModeUseAllGroups):

  ----------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  gmtpzModeIgnoreGroup    Prescribes to ignore Z values of input geometries from specified group. The \"parameters\" must contain long value determining index of the group to be ignored. If some geometric data of the group takes part in output geometry, their Z values should be interpolated from nearby geometries belonging to other groups. For example, if an edge originating from the ignored group is incident to nodes having correct Zs from other groups then Z values of internal vertices of the edge will be interpolated between the nodes. Only one group can be ignored at any moment. Hence subsequent calls of the method with gmtpzModeIgnoreGroup mode change index of the group to be ignored.
  gmtpzModeUseAllGroups   Cancels all prescriptions made by previous calls of the method. This mode will keep all original Zs and use proper values according to the operation context.
  ----------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**parameters**

***I/O:*** Input ***R/O***: **** Required only if mode is set to
gmtpzModelIgnoreGroup ***DataType***: **** Variant\
***Description:*** Contains additional data needed by particular policy.

### Remarks
