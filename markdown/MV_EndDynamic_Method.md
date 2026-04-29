# EndDynamic Method

### Description

The **EndDynamic** method restores the view matrix, stored by the
**BeginDynamic** method, as a previous view matrix. Typically, the
**BeginDynamic** and **EndDynamic** methods are used with zoom, pan,
center, and so forth, operations to provide the ability to reset the
view.

### Syntax

object.**EndDynamic**

### Elements

**object**

Required. The **GMMapView** object.

### Remarks

The **EndDynamic** method has no effect on the Map View unless the
[**BeginDynamic**](MV_BeginDynamic_Method.htm) has previously been
called to store a view.
