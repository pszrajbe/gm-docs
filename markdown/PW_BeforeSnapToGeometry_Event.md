# BeforeSnapToGeometry Event

### Description

The **BeforeSnapToGeometry** event is raised before the snap is
performed on each individual item specified in the **InputObjects**
property.

### Syntax

object\_**BeforeSnapToGeometry(*SnapItem, Cancel*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**SnapItem**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The current item to which to attempt snap.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the operation\'s \"SnapToGeometry\" processing. The default
value is False.

### Remarks
