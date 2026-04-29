# OLEServerBusyTimeout Property

### Description

The **OLEServerBusyTimeout** property returns or sets the number of
milliseconds during which an automation request will continue to be
retried before the **OLE Server Busy** dialog box is displayed.

### Syntax

object.**OLEServerBusyTimeout**

### Elements

**object**

Required. The **Application** object.

### DataType

Read/Write Long

### Remarks

The default value is 10000 (10 seconds), which matches the Windows
default value.
