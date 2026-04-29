# GetGroupBox Method

### Description

The **GetGroupBox** method returns the box (minimum bounding rectangle)
surrounding the geometry of the features within the indicated group.

### Syntax

object.**GetGroupBox(*group_ind, xmin, ymin, xmax, ymax*)**

### Elements

**object**

Required. The **TopoFactory** object.

**group_ind**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: The group for which the box is to be returned.

**xmin**

***I/O:*** Output ***R/O***: **** Required ***DataType***: **** double\
***Description:*** The lower-left x value of the bounding box.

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

The box this method returns may be used to set the group box filter of
another group. This is useful when the elements in one group cover a
much smaller area than the elements in the other group. See
SetGroupBoxFilter.
