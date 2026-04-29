# AfterAddCoincidentVertex Event

### Description

The **AfterAddCoincidentVertex** event is raised to indicate whether or
not the process that adds a coincident vertex to the snapped feature at
the snap point was performed. If the process was performed, it does not
necessarily mean that a coincident vertex was added to the snapped
feature.

### Syntax

object\_**AfterAddCoincidentVertex(*Canceled, CoincidentVertexAdded*)**

### Elements

**object**

Required. The **CustomUpdateSnappedFeatureAdvsr** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not the process that adds a
coincident vertex to the snapped feature at the snap point was canceled.

**CoincidentVertexAdded**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** If the *Canceled* argument is False, this argument
indicates whether or not a coincident vertex was added to the snapped
feature. If the *Canceled* argument is True, this argument is False.

### Remarks
