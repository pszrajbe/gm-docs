# GetLastInputGeometryBox Method

### Description

The **GetLastInputGeometryBox** method returns the box (minimum bounding
rectangle) surrounding the geometry which was last input via one of the
"add" methods.

### Syntax

object.**GetLastInputGeometryBox(*xmin, ymin, xmax, ymax*)**

### Elements

**object**

Required. The **TopoFactory** object.

**xmin**

***I/O:*** Output ***R/O***: Required ***DataType***: double\
***Description***: The lower-left x value of the bounding box.

**ymin**

***I/O:*** Output ***R/O***: **** Required ***DataType***: **** double\
***Description:*** The lower-left y value of the bounding box.

**xmax**

***I/O:*** Output ***R/O***: **** Required ***DataType***: **** double\
***Description:*** The upper-right x value of the bounding box.

**ymax**

***I/O:*** Output ***R/O***: **** Required ***DataType***: **** double\
***Description:*** The upper-right y value of the bounding box.

### Remarks

This method returns the actual MBR of the last geometry input, without
regard to any group box filter.
