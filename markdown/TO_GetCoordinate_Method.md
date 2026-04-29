# GetCoordinate Method

### Description

The **GetCoordinate** method returns the coordinate of the node.

### Syntax

object.**GetCoordinate(*x, y, z*)**

### Elements

**object**

Required. The **TopoNode** object.

**x**

***I/O:*** Output ***R/O***: Required ***DataType***: double\
***Description***: x value of the node coordinate.

**y**

***I/O:*** Output ***R/O***: **** Required ***DataType***: **** double\
***Description:*** y value of the node coordinate.

**z**

***I/O:*** **** Output ***R/O***: **** Required ***DataType***: ****
double\
***Description:*** z value of the node coordinate.

### Remarks

This method provides more efficient/direct access to the coordinates of
a node without the overhead of creating and decomposing a blob.
