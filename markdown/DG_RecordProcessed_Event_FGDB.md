# RecordProcessed Event

[Example](https://sgisupport.intergraph.com/infocenter/index?page=content&id=CE2330)

### Description

The **RecordProcessed** event is fired by the export service in order to
communicate progress and permit the interruption of processing.

### Syntax

object\_**RecordProcessed(*lNumberOfRecordsProcessed,
\*pvbCancelRemainingRecords*)**

### Elements

**object**

Required. The **ExportToFGDBService** Interface.

**lNumberOfRecordsProcessed**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: A long integer input to the event handler that
represents the number of records that have been processed.

**\*pvbCancelRemainingRecords**

***I/O***: Input/Output ***R/O***: Required ***DataType***:
VARIANT_BOOL\
***Description***: A boolean argument input to and output by the event
handler that can be set to True by the event handler if processing of
the remaining records needs to be stopped.

### Return Value

***DataType***:\
***Description***:

### Remarks

By default, this event is fired once per second and after processing all
records, with the *lNumberOfRecordsProcessed* argument set to the
cumulative sum of the records that have been processed to that point.

The value of the *pvbCancelRemainingRecords* argument returned by the
event handler must be examined to determine whether to terminate or to
continue processing the remaining records.
