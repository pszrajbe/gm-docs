# GetFaceByPoint Method

### Description

The **GetFaceByPoint** method returns the **TopoFace** that entirely
contains the given coordinate location, if any.

### Syntax

object.**GetFaceByPoint(*x, y*)**

### Elements

**object**

Required. The **TopoSystem** object.

**x**

***I/O:*** Input ***R/O***: Required ***DataType***: double\
***Description***: The x value of the point.

**y**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** double\
***Description:*** The y value of the point

### Return Value

***DataType***: **TopoFace**\*\
***Description:*** See [**TopoFace**](TO_TopoFace_Object.htm) Object.

### Remarks

If the X,Y location falls entirely within any individual **TopoFace**,
then that **TopoFace** is returned, even if the face is face 0 (the
unbounded face). If the X,Y location falls on an edge or a node, then
the face to the right/above the edge/node is returned.
