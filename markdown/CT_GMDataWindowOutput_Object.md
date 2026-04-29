# GMDataWindowOutput Object

### Description

The **GMDataWindowOutput** object allows a recordset to be output to a
data window through a single reusable control.

Properties for **GMDataWindowOutput** object provide the following
controls:

- Specify the input recordset to be output to a data window.
- Specify the application associated with the object.

This control also has an **Execute** method, which actually performs the
output operation. Specific characteristics of this control are listed
below:

- The data window combobox allows a data window name to be keyed in or
  one to be selected from the list. All data window(s) in current
  **Windows** collection are listed. The default selection is to create
  a new data window "DataWindow\<identifier\>" where \<idenitifier\> is
  a unique integer identifier.
- If an existing window is selected or keyed in, it is made active. The
  existing window's contents are replaced by the control's input
  recordset.
- If a new data window is keyed in, the name cannot be empty string, but
  can contain spaces. The new data window is created and made active,
  and the name keyed in is assigned to the title of the new data window
  (**DataWindow.Caption**). All displayable columns in control's input
  recordset are displayed.
- The data view caption name is set to the **Name** property of the
  **Query** object associated with the control's input recordset. If no
  **Query** object is available, The **Name** property of the
  **GRecordset** is used.

### Remarks

The following list describes specific validation characteristics and
rules of this control:

- When **Application** property is set to GeoMedia, the data window
  combobox is populated but remains disabled.
- When **Application** property is set to NULL, the data window combobox
  is cleared and disabled.
- Both the **Application** and **InputRecordset** properties must be set
  for the data window combobox to be enabled. If one or neither of the
  properties is set, both are disabled.
- The **Execute** method requires both the **Application** and
  **InputRecordset** properties to be set.
