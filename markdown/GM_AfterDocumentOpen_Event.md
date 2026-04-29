# AfterDocumentOpen Event

### Description

The **AfterDocumentOpen** event notifies listeners that the Application
Document (that is, the geoworkspace) has finished opening.

### Syntax

object\_**AfterDocumentOpen(*canceled*)**

### Elements

**object**

Required. The **Application** object.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that Document Open was terminated, so any
unprocessed items should be cleaned up.

### Return Value

None

### Remarks

An **AfterDocumentOpen** event is called for each
**BeforeDocumentOpen**, regardless of whether the DocumentOpen operation
was canceled.
