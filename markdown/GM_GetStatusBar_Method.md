# GetStatusBar Method

### Description

The **GetStatusBar** method returns the message currently displayed in
the specified status bar panel.

### Syntax

object.**GetStatusBar(*nPanel*)**

### Elements

**object**

Required. The **Application** object.

**nPanel**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of the status bar panel containing the
message to return. This number can be a value between 1 and 5.

### Return Value

***DataType:*** String\
***Description:*** The message string from the specified panel.

### Remarks
