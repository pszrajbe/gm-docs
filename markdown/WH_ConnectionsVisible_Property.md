# ConnectionsVisible Property

### Description

The **ConnectionsVisible** property filters the contents of the
**Connection** type list box. This property must be set by the caller of
the dialog box if filtering based on the connection mode (read-only or
read-write) is needed.

### Syntax

object.**ConnectionsVisible**

### Elements

**object**

Required. The **NewConnectionDialog** object.

### DataType

Read-Write Bitmask (Long)

### Remarks

The default value is 3 (*gmcvReadOnly* + *gmcvReadWrite*). The possible
values for this mask are the following:

- *gmcvReadOnly* (1) Lists only the read-only connections
- *gmcvReadWrite* (2) Lists only the read-write connections

For example, this property might be used to present only read-write
connections as options for the target warehouse connection.
