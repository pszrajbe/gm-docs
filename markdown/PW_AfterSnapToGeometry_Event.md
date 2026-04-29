# AfterSnapToGeometry Event

### Description

The **AfterSnapToGeometry** event is raised after the snap has been
performed on an item in the **InputObjects** property.

### Syntax

object\_**AfterSnapToGeometry(*Canceled, SnapOperationResult*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not the \"SnapToGeometry\"
processing was canceled. The default value is False.

**SnapOperationResult**

***I/O:*** Output ***R/O:*** Required ***DataType:*** **SnapResult**\
***Description:*** The results computed from the Snap Operation.

### Remarks
