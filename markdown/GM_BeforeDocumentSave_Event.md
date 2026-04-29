# BeforeDocumentSave Event

### Description

The **BeforeDocumentSave** event notifies listeners that the Application
Document (that is, the geoworkspace) is preparing to save.

### Syntax

object\_**BeforeDocumentSave(*fileName, cancel*)**

### Elements

**object**

Required. The **Application** object.

**fileName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: Provides the full path and name of the file to be
saved.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks

This event is fired when the **Document** object receives the
**OnSaveDocument** message.
