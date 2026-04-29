# GetDigitizeMode Method

### Description

The **GetDigitizeMode** method returns the mode which determines how a
specific geometry object should be digitized.

### Syntax

object.**GetDigitizeMode(*Item*)**

### Elements

**object**

Required. The **GeometryDigitizeService** object.

**Item**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description***: The geometry object in the
**GeometryDigitizeService** for which to get the digitize mode. The item
can be designated by the variable used for the geometry object when it
was appended to the service or by its index within the service.

### Return Value

***DataType***: Long

### Remarks

Each geometry object supports a default mode and may define their own
additional modes. For example, an **Arc** geometry can be digitized by
providing the start point, a point on the arc, and then the end point,
or by providing the start point, end point, and then a point on the arc.
