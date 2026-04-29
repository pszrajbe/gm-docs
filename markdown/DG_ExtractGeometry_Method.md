# ExtractGeometry Method

### Description

The **ExtractGeometry** method extracts a portion of an existing
geometry.

### Syntax

object.**ExtractGeometry(*StartPoint, EndPoint, ReversePoints,
InputGeometry, OutputGeometry*)**

### Elements

**object**

Required. The **GeometryMath** object.

**StartPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: The point from where extraction begins.

**EndPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: The point where extraction ends.

**ReversePoints**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether the extracted points are in
reversed in order.

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The geometry from which to extract points. The input
geometry can be a line, polyline, composite polyline, arc, polygon,
composite polygon, collection, rectangle, or a boundary geometry.

**OutputGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***: The extracted geometry. The extracted geometry can be
a line, polyline, composite polyline or an arc.

### Remarks

To use the **ExtractGeometry** method for collections, the start and end
points must be on the same item in the collection. The only exception is
when the items share end points.
