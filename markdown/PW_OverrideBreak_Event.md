# OverrideBreak Event

### Description

The **OverrideBreak** event is raised to give the event handler the
ability to override the operation\'s break behavior with its own.

### Syntax

object\_**OverrideBreak(*Cancel, Overridden, FeatureBroken,
NewFeature1Bookmark, NewFeature1Geometry, NewFeature2Bookmark,
NewFeature2Geometry*)**

### Elements

**object**

Required. The **CustomUpdateSnappedFeatureAdvsr** object

**Cancel**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** On input, if the *Overridden* argument is False, then
on output, this argument is set by the event handler to indicate whether
or not to cancel the operation\'s breaking of the snapped feature
without overriding it. The default value is False. On input, if the
*Overridden* argument is True, the operation ignores this argument.

**Overridden**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** On input, this argument indicates whether or not
another event handler has already overridden the operation\'s break
behavior. If True, none of the argument values can be changed. If False,
then on output, if the *Cancel* argument is False, this argument is set
by the event handler to indicate that the operation\'s break behavior
was overridden. For the first event handler, the default value is False.
If the *Cancel* argument is True, this argument is ignored by the
operation.

**FeatureBroken**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** On input, if the *Overridden* argument is True, this
argument indicates whether or not another event handler has already
broken the feature. On input, if the *Overridden* argument is False,
then on output, if the *Cancel* argument is False, and the *Overridden*
argument is True, this argument is set by the event handler to indicate
whether or not the feature was broken. The default value is False in
this case. If either the *Cancel* argument is True, or the *Overridden*
argument is False, the operation ignores this argument.

**NewFeature1Bookmark**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** On input, if the *Overridden* argument is True, and
the *FeatureBroken* argument is True, then for the first feature
resulting from another event handler breaking the snapped feature, this
argument indicates that first feature\'s bookmark in the **GRecordset**
object from the **InputSnapResult** property. If the *FeatureBroken*
argument is False, this argument is empty. On input, if the *Overridden*
argument is False, then on output, if the *Cancel* argument is False,
the *Overridden* argument is True, and the *FeatureBroken* argument is
True, then for the first feature resulting from breaking the snapped
feature, this argument is set by the event handler to indicate that
first feature\'s bookmark in the **GRecordset** object from the
**InputSnapResult** property. If the *Cancel* argument is True, the
*Overridden* argument is False, or the *FeatureBroken* argument is
False, the operation ignores this argument.

**NewFeature1Geometry**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** On input, if the *Overridden* argument is True, and
the *FeatureBroken* argument is True, this argument indicates the
geometry of the first feature resulting from another event handler
breaking the snapped feature. If the *FeatureBroken* argument is False,
this argument is null. On input, if the *Overridden* argument is False,
then on output, if the *Cancel* argument is False, the *Overridden*
argument is True, and the *FeatureBroken* argument is True, then this
argument is set by the event handler to indicate the geometry of the
first feature resulting from breaking the snapped feature. If the
*Cancel* argument is True, the *Overridden* argument is False, or the
*FeatureBroken* argument is False, the operation ignores this argument.

**NewFeature2Bookmark**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** On input, if the *Overridden* argument is True, and
the *FeatureBroken* argument is True, then for the second feature
resulting from another event handler breaking the snapped feature, this
argument indicates that second feature\'s bookmark in the **GRecordset**
object from the **InputSnapResult** property. If the *FeatureBroken*
argument is False, this argument is empty. On input, if the *Overridden*
argument is False, then on output, if the *Cancel* argument is False,
the *Overridden* argument is True, and the *FeatureBroken* argument is
True, then for the second feature resulting from breaking the snapped
feature, this argument is set by the event handler to indicate that
second feature\'s bookmark in the **GRecordset** object from the
**InputSnapRsult** property. If the *Cancel* argument is True, the
*Overridden* argument is False, or the *FeatureBroken* argument is
False, the operation ignores this argument

**NewFeature2Geometry**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** On input, if the *Overridden* argument is True, and
the *FeatureBroken* argument is True, this argument indicates the
geometry of the second feature resulting from another event handler
breaking the snapped feature. If the *FeatureBroken* argument is False,
this argument is null. On input, if the *Overridden* argument is False,
then on output, if the *Cancel* argument is False, the *Overridden*
argument is True, and the *FeatureBroken* argument is True, then this
argument is set by the event handler to indicate the geometry of the
second feature resulting from breaking the snapped feature. If the
*Cancel* argument is True, the *Overridden* argument is False, or the
*FeatureBroken* argument is False, the operation ignores this argument.

### Remarks
