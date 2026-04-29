# BeginDynamic Method

### Description

The **BeginDynamic** method saves the current view matrix in a Map View
member variable. Typically, the **BeginDynamic** and **EndDynamic**
methods are used with zoom, pan, center, and so forth, operations to
provide the ability to reset the view.

### Syntax

object.**BeginDynamic**

### Elements

**object**

Required. The **GMMapView** object.

### Remarks

The [**EndDynamic**](MV_EndDynamic_Method.htm) method restores the view
stored by the **BeginDynamic** method.
