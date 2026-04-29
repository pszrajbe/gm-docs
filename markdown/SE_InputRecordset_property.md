# InputRecordset Property

### Description

The **InputRecordset** property specifies the **GRecordset** to be
output to a table.

### Syntax

object.**InputRecordset**

### Elements

**object**

Required. The **OutputToTableService** object.

### DataType

Read/write **GRecordset** object

### Remarks

This property is required and has no default value.

The **GRecordset** generated through the **OriginatingPipe** and
**OpenRecordset** method on the **GDatabase** object can be assigned to
this property.

If the input recordset\'s fields support the **Displayable** property
through the **ExtendedPropertySet** (EPS), all displayable and spatial
fields are added to the output table (nondisplayable fields are not
added to the output table).

If the input recordset\'s fields do not support the **Displayable**
property through EPS, all fields are added to the output table.

During the **Execute** method:

- *Persisting key status and values of the source primary key depend on
  the* **NewTableKeyMode** *and* the **NewTableAutonumberMode**
  *properties.*
- The transformation of the input **GRecordset**\'s geometry is done
  only if the input geometry field supports the \"CoordSystem\"
  extension.
- The transformation of the input **GRecordset**\'s geometry is
  dependent on the **OutputCoordSystem** property.

If the input recordset has multiple geometry fields:

- The input recordset will be output after transforming each geometry
  field into the specified coordinate system or target warehouse\'s
  default coordinate system format.
