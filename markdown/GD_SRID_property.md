# SRID Property

### Description

The **SRID** property represents the Spatial Reference ID (SRID) of the
SQL parameter.

### Syntax

object.**SRID**

### Elements

**object**

Required. The **SQLParameter** interface.

### DataType

Read-Write Long

### Remarks

The property is optional. It is only used for spatial types when the
extension creates new geometry objects in the database. If it is not
specified, the extension will use the default SRID defined in the
database. This property becomes read-only after the first **Execute** is
called for the statement.
