# BeforeAddCoincidentVertex Event

### Description

The **BeforeAddCoincidentVertex** event is raised to indicate that the
process of adding a coincident vertex to the snapped feature at the snap
point is about to begin.

### Syntax

object\_**BeforeAddCoincidentVertex(*Cancel*)**

### Elements

**object**

Required. The **CustomUpdateSnappedFeatureAdvsr** object

**Cancel**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the operation\'s adding of a coincident vertex to the snapped
feature. The default value is False.

### Remarks
