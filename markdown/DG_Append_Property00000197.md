# Append Property

### Description

The **Append** property specifies whether to replace the contents or to
append to the contents of the existing output file.

When appending data to an existing output file, the feature class
definition of the input feature class recordset must match that of the
existing output shape file.

The following workflow is used to check for the exact match of the
feature class definition between the input feature class recordset and
the existing output (*.dbf, .shp*) files:

- From the input feature class recordset, the GDO Geometry type value is
  read from the geometry **GField**. This value is converted to its
  equivalent shape type and is compared with the shape type of the
  existing output target (*.shp*) file. If the two values match, the
  workflow proceeds with attribute field validation; otherwise, an
  exception is raised.
- Each attribute field in the input feature class recordset is converted
  to an equivalent dBASE field. Each of these fields is then compared
  against its counterpart from the existing target *.dbf* file. This
  field comparison looks for the exact match of the field name, type,
  and field length.

### Syntax

object.**Append**

### Elements

**object**

Required. The **ExportToShapeFileService** object.

### DataType

Read-Write Boolean

### Remarks

The default value is False.
