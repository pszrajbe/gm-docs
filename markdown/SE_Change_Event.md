# Change Event

### Description

The **Change** event fires when a preference is created, deleted, or
modified. This event has parameters that specify the preference name
that was modified, the new value is contains, the preference type (user
or session), and the change type (add, modify, or delete).

### Syntax

object\_ **Change (*Name*, *value*, *Storage*, *Action*)**

### Elements

**object**

Required. The **PreferenceSet** object

**Name**

***I/O***: Output ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of modified preference.

**Value**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** New value of modified preference.

**Storage**

***I/O***: Output ***R/O:*** Required ***DataType:*** Integer\
***Description:*** A constant value specifying new value of modified
preference.

[![](list.gif){border="0" width="12"
height="11"}](SE_untitled00000114.htm) Select to display values for this
argument.

**Action**

***I/O***: Output ***R/O:*** Required ***DataType:*** Integer\
***Description:*** A constant value specifying type of modification.

[![](list.gif){border="0" width="12"
height="11"}](SE_untitled00000115.htm) Select to display values for this
argument.

### Remarks
