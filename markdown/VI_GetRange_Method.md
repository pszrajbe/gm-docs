# GetRange Method

### Description

The **GetRange** method returns the rendered range of the
**DisplayedObjects** object. The range is in world coordinates. This
range spans from the lower-left to the upper-right of the Map View that
is represented by GMObjects in the **DisplayedObjects** collection
object.

### Syntax

object.**GetRange(*x1,*** ***y1,** **z1,** **x2,** **y2,** **z2*****)**

### Elements

**object**

Required. The **DisplayedObjects** object.

**x1**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* world coordinate of the lower-left extent of
the GMObjects in the **DisplayedObjects** collection.

**y1**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* world coordinate of the lower-left extent of
the GMObjects in the **DisplayedObjects** collection.

**z1**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* world coordinate of the lower-left extent of
the GMObjects in the **DisplayedObjects** collection.

**x2**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* world coordinate of the upper-right extent of
the GMObjects in the **DisplayedObjects** collection.

**y2**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* world coordinate of the upper-right extent of
the GMObjects in the **DisplayedObjects** collection.

**z2**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* world coordinate of the upper-right extent of
the GMObjects in the **DisplayedObjects** collection.

### Remarks

If the style for the object selected is "Size remains constant as
display scale changes," the rendering of the object (thickness of lines,
and so forth) will change as you zoom in and out. (The user will not see
the line thickness change.) If the "Size remains constant as display
scale changes" option is unchecked, the rendering of the object will not
change as you zoom in and out. (The user will see the line get thicker
when zooming in.) This method therefore returns the *rendered* range
(rather than the database range) of the object.
