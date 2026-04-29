# AfterBreak Event

### Description

The **AfterBreak** event is raised to indicate whether or not the
process of breaking the snapped feature at the snap point was performed.
If the process was performed, it does not necessarily mean that the
snapped feature was broken.

### Syntax

object\_**AfterBreak(*Canceled, FeatureBroken, NewFeature1Bookmark,
NewFeature1Geometry, NewFeature2Bookmark, NewFeature2Geometry*)**

### Elements

**object**

Required. The **CustomUpdateSnappedFeatureAdvsr** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not the process of breaking the
snapped feature at the snap point was canceled.

**FeatureBroken**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** If the *Canceled* argument is False, this argument
indicates whether or not the snapped feature was broken at the snap
point. If the *Canceled* argument is True, this argument is False.

**NewFeature1Bookmark**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** If the *Canceled* argument is False, and the
*FeatureBroken* argument is True, then for the first feature resulting
from breaking the snapped feature, this argument specifies that first
feature\'s bookmark in the **GRecordset** object from the **SnapResult**
property. If the *Canceled* argument is True, or the *FeatureBroken*
argument is False, this argument is empty.

**NewFeature1Geometry**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** If the *Canceled* argument is False, and the
*FeatureBroken* argument is True, this argument specifies the geometry
of the first feature resulting from breaking the snapped feature. If the
*Canceled* argument is True, or the *FeatureBroken* argument is False,
this argument is null.

**NewFeature2Bookmark**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** If the *Canceled* argument is False, and the
*FeatureBroken* argument is True, then for the second feature resulting
from breaking the snapped feature, this argument specifies that second
feature\'s bookmark in the **GRecordset** object from the **SnapResult**
property. If the *Canceled* argument is True, or the *FeatureBroken*
argument is False, this argument is empty.

**NewFeature2Geometry**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** If the *Canceled* argument is False, and the
*FeatureBroken* argument is True, this argument specifies the geometry
of the second feature resulting from breaking the snapped feature. If
the *Canceled* argument is True, or the *FeatureBroken* argument is
False, this argument is null.

### Remarks
