# GetCommandProperties Method

### Description

The **GetCommandProperties** method returns command type and modeless
listener level for the specified command.

### Syntax

object.**GetCommandProperties(*progId*,*commandType*,*modelessListenerLevel***)

### Elements

**object**

Required. The **Application** object.

**progId**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The programmatic identifier of the command for the
which command type and modeless listener level are being requested.

**commandType**

***I/O***: Output ***R/O***: Required ***DataType***: long\
***Description***: The command type (0 - Modeless, 1 - Modal) for the
specified programmatic identifier of the command.

**modelessListenerLevel**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The listener level for the specified programmatic
identifier of the modeless command.

### Return Value

None

### Remarks

The listener levels for modeless commands are:\
0 - Not a map view listener\
1 - Tracker\
2 - Selection\
3 - Placement\
4 - Editing\
5 - View Change\
6 - Define Sub View
