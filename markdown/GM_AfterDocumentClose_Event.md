# AfterDocumentClose Event

### Description

The **AfterDocumentClose** event notifies listeners that the Application
Document (that is, the GeoWorkspace) has finished closing.

### Syntax

object\_**AfterDocumentClose(*canceled*)**

### Elements

**object**

Required. The **Application** object.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that Document Close was terminated, so any
unprocessed items should be cleaned up.

### Return Value

None

### Remarks

An **AfterDocumentClose** event is called for each
**BeforeDocumentClose**, regardless of whether the DocumentClose
operation was canceled.
