# RecordProcessed Event

### Description

The **RecordProcessed** event notifies listeners that a number of rows
have been placed on the clipboard. The purpose of this event is to
provide users with the ability to do progress reporting and
interrupting.

### Syntax

object\_**RecordProcessed(*IProcessedRecords, ErrorMessage,
vbCancelRemainingRecords*)**

### Elements

**object**

Required. The **ClipboardService** object.

**IProcessedRecords**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The number of rows of data that have been placed on
the clipboard.

**ErrorMessage**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: Can be used to determine if an error has occurred
(check if not null), as well as to present an error to the user by
showing it in the user interface.

**vbCancelRemainingRecords**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated.

### Remarks
