# AfterDocumentSave Event

### Description

The **AfterDocumentSave** event notifies listeners that the Application
Document (that is, the geoworkspace) has finished saving.

### Syntax

object\_**AfterDocumentSave(*canceled*)**

### Elements

**object**

Required. The **Application** object.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that Document Save was terminated, so any
unprocessed items should be cleaned up.

### Return Value

None

### Remarks

An **AfterDocumentSave** event is called for each
**BeforeDocumentSave**, regardless of whether the **DocumentSave**
operation was canceled.
