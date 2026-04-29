# RecordProcessed Event

### Description

The **RecordProcessed** event is fired after a row has been inserted,
appended, or updated.

### Syntax

object\_**RecordProcessed(*lProcessedRecords,
vbCancelRemainingRecords*)**

### Elements

**object**

Required. The **OutputToTableService** object.

**lProcessedRecords**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The number of rows that have been updated while
running the **Execute** method.

**vbCancelRemainingRecords**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Set by default to False, but when the listener of
this method wants to stop the insert, append, or update process, one can
change this value to True; the process then immediately stops, and the
**Execute** method raises an exception. This might occur, for example,
if the application decides to terminate processing after receipt of an
error, or if the user wants to interrupt the process.
