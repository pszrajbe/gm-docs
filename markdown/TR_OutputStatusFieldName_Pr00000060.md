# OutputStatusFieldName Property

### Description

The **OutputStatusFieldName** property specifies the name of the output
field containing a textual description of the outcome of the dynamic
segmentation process. The field is of type *gdbText*. It is a read-only
field.

### Syntax

object.**OutputStatusFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The status field contains localized strings that contain the outcome of
the segmentation process. If the event is located successfully, no
message will be output. Possible messages for each record include:

NULL.\
Event Located. Event distance is out of range and has been trucated.\
Unable to locate event. Matching measure has zero length.\
Unable to locate event. Matching measure has negative length. Verify
FromMeasure and ToMeasure fields.\
Unable to locate event. Event occurs before start of the measure.\
Unable to locate event. Event occurs after the end of the measure.\
Unable to locate event. No Specified error.\
Unable to locate event. A matching key could not be found in the
traversal recordset.\
Unable to locate event. Start Offset is less than zero.\
Unable to locate event. Start Offset is out of range.\
Unable to locate event. Ending Offset is less than zero.\
Unable to locate event. Event has a negative length.\
Event Located but an error occured while attempting to create the
geometry.\
Unable to locate event. The Event has one or more NULL key field
values.\
Event Located. An error occured while offsetting the geometry.\
Unable to locate event. An error while creating the event key.\
Unable to locate event. A matching marker could not be found in the
marker recordset.\
Unable to locate event. One or more wrong type fields are found in the
LRS recordset.\
Unable to locate event. One or more wrong type fields are found in the
event recordset.
