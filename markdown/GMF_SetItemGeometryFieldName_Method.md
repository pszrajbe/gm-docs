# SetItemGeometryFieldName Method

### Description

The **SetItemGeometryFieldName** method is used to identify a field in
the queue recordset as a Geometry field to be presented in the *Queuing
Map Window*. This method can be called multiple times for multiple
geometry field names for the same queue.

### Syntax

object.**SetItemGeometryFieldName(*Qname, GeometryFieldName, Style,
UseforMBR*)**

### Elements

**object**

Required. The **GMQueuedEdit Control** object.

**Qname**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: The name of the queue. The queue must exist before this
method is called. Use **GMQueueOutput** control to create the queue.

**GeometryFieldName**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: Defines the geometry field in the recordset to display
in the Queued Edited Map Window.

**Style**

***I/O***: Input ***R/O***: Optional ***DataType***: Object***\
Description***: The style object that sets the initial legend symbology
for the associated geometry field. If not specified, a random style is
generated.

**UseforMBR**

***I/O***: Input ***R/O***: Optional ***DataType***: Boolean***\
Description***: Specifies whether the geometry field should be part of
the queued item\'s MBR. This is used for fitting the item in the
*Queuing Map Window*. The default value is True.

### Return Value

The following error may be returned if the method fails:

GM_QED_NoQueueFoundForQueue - 0x9C43 -\"No queue found for queue name\"

GM_QED_NotaGeometryField - 0x9C45 -\" Invalid or non existent geometry
field in queue\"

### Remarks

If this is not set, all of the geometry in the record row is displayed.
