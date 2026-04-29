# ZoomFactor Property

### Description

The **ZoomFactor** property sets or gets the multiplication/division
factor applied to an object\'s display size when the
[**Zoom**](MV_Zoom_Method.htm) is used. For example, setting the
**ZoomFactor** property to 3 results in the displaying of objects at 3
times their original size when zooming in and the displaying of objects
at 1/3 their original size when zooming out.

### Syntax

object.**ZoomFactor**

### Elements

**object**

Required. The **GMMapview** object.

### DataType

Read-write Double

### Remarks

The **ZoomFactor** property must be set to a positive value. Otherwise,
an error results.
