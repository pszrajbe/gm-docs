# DisableModificationLogging Property

### Description

The **DisableModificationLogging** property improves performance by
turning off modification logging for those data servers which support
this mode.

### Syntax

object.**DisableModificationLogging**

### Elements

**object**

Required. The **OutputToTableService** object.

### DataType

Read/write Boolean

### Remarks

This property is optional and has a default value of True.

This property is ignored when in a mode in which a new table is created.
Modification logging is always disabled in this case.

This property must be used with caution. If not set to False, the caller
is responsible for ensuring that any existing recordsets on the output
table are closed and re-opened as needed.

Not all data servers or configurations support the on-the-fly disabling
of modification logging, even if this property is set to True.
