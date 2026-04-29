# GMProperties Object

### Description

The **GMProperties** control provides an automated mechanism to review
or edit the properties of a record within a **GRecordset**. It displays
two tabs that carry general and attribute information, respectively. The
control is used in the **Select Set Properties** and **Insert Feature**
commands. The **GMProperties** control has a public automation interface
that can be used by command writers and customizers in the application.

### Remarks

The control requires True DBGrid Pro 7.0 (from ComponentOne, LLC).
Otherwise, the control does not operate.

The **GMProperties** control is resizable. When it is resized, the
control fits itself to the size of its new container object.

The **GMProperties** control requires the Name extension on the
**GRecordset** used with the control; therefore, any recordset produced
with the **OpenRecordset** method will not work with the
**GMProperties** control.

If you are using a recordset produced by **CustomDataPipe** as input to
the **GMProperties** control---and if you want a field in that recordset
to be highlighted in red on the control (a required field)---you must
set the **GField.Required** property to TRUE on the newly created
**GField** used in the **CustomDataPipe**.
