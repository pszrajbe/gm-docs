# OutputCoordSystem Property

### Description

The **OutputCoordSystem** property specifies the coordinate system of
the target feature class\'s geometry field(s).

### Syntax

object.**OutputCoordSystem**

### Elements

**object**

Required. The **OutputToTableService** object.

### DataType

Read/write **CoordSystem** object

### Remarks

This is an optional property that has no default value. This property is
relevant only while creating a new table in the target warehouse; that
is, when using *gmopmCreateNewTable* and *gmopmNewOrAppend* (applicable
to *New* only).

An error will occur if this value is set and if either of the following
conditions are true:

- If the CS of the input geometry field does not exist in the source
  warehouse.
- If unable to get the **CoordSystem** extension due to a \"vanilla\"
  input **GRecordset**.

The coordinate system transformation will be carried out as follows:

If this property is **set** and the geometry type is either **vector**
or **raster**:

- If the specified coordinate system object does not exist in the target
  warehouse\'s **GCoordSystem** table, the service copies the specified
  coordinate system to the **GCoordSystem** table.
- The service outputs the feature class in the specified coordinate
  system.

If this property is **not set** and the geometry type is **raster**:

- The service outputs the feature class in its own coordinate system.
- If the *InputRecordset\'s* coordinate system object does not exist in
  target warehouse, the service copies the InputRecordset\'s coordinate
  system object to the **GCoordSystem** table.

If this property is **not set** and the geometry type is **vector**:

- The service outputs the feature class in the target warehouse\'s
  default coordinate system.

In the case of *gmopmNewOrAppend* (applicable to **Append** only),
*gmopmAppendToTable*, *gmopmUpdateTable*, and
*gmopmAppendAndUpdateTable* modes, the value of this property is
ignored. In these modes, the feature class is appended or updated in the
target coordinate system.
