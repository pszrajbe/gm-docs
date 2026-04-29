# PauseGeometry Method

### Description

The **PauseGeometry** method removes the current dynamic point from the
display (stops rubberbanding). The current geometry is still displayed
up to the last **AddPoint**. This method can be used to allow windowing
commands to interrupt the command.

### Syntax

object.**PauseGeometry**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### Return Value

***DataType***: Long\
***Description:***

*Error_BeginEndViolation* Method called outside Begin/End calls

*Failure* Failure of some underlying service (such as **CreateObject**)

*Success* Success

### Remarks

This method is often used with the **IgnoreEvents** event.

This method can only be called between calls to **BeginGeometry** and
**EndGeometry**.
