# SetGroupBoxFilter Method

### Description

The **SetGroupBoxFilter** method identifies a box representing an area
of interest outside of which geometry added to the group is discarded.

### Syntax

object.

SetGroupBoxFilter(*group_ind, xleft, ybottom, xright, ytop)*

### Elements

**object**

Required. The **TopoFactory** object.

**group_ind**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: The group for which the box filter is to be set.

**xleft**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** double\
***Description:*** The lower-left x value of the bounding box.

**ybottom**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** double\
***Description:*** The lower-left y value of the bounding box.

**xright**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** double\
***Description:*** The upper-right x value of the bounding box.

**ytop**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** double\
***Description:*** The upper-right y value of the bounding box.

### Remarks

This method may be called at any time, either prior to adding geometries
or after geometries have already been added to the group.

When a geometry is added to a group which has a group box filter set,
these things occur:

1.  The MBR of the geometry is checked to see if it overlaps the box
    filter.
2.  If no, then the geometry is discarded.
3.  If yes, then the geometry is added to the group, and the group's
    GroupBox is adjusted accordingly.

When a group box filter is set on a group which already has geometry,
these things occur:

Existing geometries are discarded if their MBRs do not overlap the box
filter.

The group's GroupBox is adjusted accordingly.
