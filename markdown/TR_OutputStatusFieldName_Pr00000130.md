# OutputStatusFieldName Property

### Description

The **OutputStatusFieldName** property specifies the name of the output
field containing a textual description of the outcome of the Event
Conversion process. The field is of type *gdbText*. It is a read-only
field.

### Syntax

object.**OutputStatusFieldName**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write String

### Remarks

The status field contains localized strings that contain the outcome of
the Conversion process. If the Event is located successfully, no message
will be output. Possible messages for each record can be \"NULL\", or,
\"Unable to locate event.\" followed by:

No specified error.\
An error while creating the event key.\
The Event has one or more NULL key field values.\
No valid matching record could be found in the LRS recordset.\
No valid matching record could be found in the Marker recordset.\
Matchine measure has zero length.\
Matching measure has negative length. Verify FromMeasure and ToMeasure
fields.\
One or more fields contain wrong type values in Event recordset.\
One or more fields contain wrong type values in LRS recordset.\
One or more fields contain wrong type values in Marker recordset.\
Error occurred in extracting geometry.\
Error occurred in converting process.\
LRS feature is not of marker type.\
The geometry of matching LRS is null or invalid.\
A matching internal marker could not be found in the LRS recordset.\
No LRS geometry is within the snap tolerance for this event.
