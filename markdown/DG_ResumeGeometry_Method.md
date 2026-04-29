# ResumeGeometry Method

### Description

The **ResumeGeometry** method restarts placement and dynamics after a
**PauseGeometry** call.

### Syntax

object.**ResumeGeometry**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### Return Value

***DataType***: Long

*Error_BeginEndViolation* Method called outside Begin/End calls

*Failure* Failure of some underlying service (such as **CreateObject**)

*Success* Success

### Remarks

This method is often used with the **RestoreEvents** event.

This method can only be called between calls to **BeginGeometry** and
**EndGeometry**.
