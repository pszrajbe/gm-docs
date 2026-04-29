# BeforeSetRecordset Event

### Description

The **BeforeSetRecordset** event fires when a recordset is set on the
Data View control through the **SetRecordset** method. This event will
be fired before the recordset is actually being used in the control.

### Syntax

object\_**BeforeSetRecordset(*pGRecordset*)**

### Elements

**object**

Required. The **GMDataview** object

**pGRecordset**

***I/O:*** Input, Output ***R/O:*** Optional ***DataType:*** GRecordset\
***Description:*** The pGRecordset is the **GRecordset** which has been
set on the Data View control. The handlers listening to this event will
receive the input recordset and may optionally modify or replace the
recordset before passing it back to the data view.

When multiple event handlers are listening to this event, any subsequent
handler receives the recordset modified by the previous handler. The
Data View control consumes the recordset obtained from the last event
handler. The order of execution of event handlers is Last-In- First-Out;
the event handler registered first is executed last.

### Remarks

***pGRecordset:*** It is optional for event handler to set *pGRecordset*
back. Data View control will always pass the recordset to the handler.

### Example

Private Sub GMDataview1_BeforeSetRecordset(pGRecordset As
GDO.GRecordset)\
\'\
\' You add code here for what you want to do when receiving this event
and send back the changed/modified recordset.\
\'\
End sub
