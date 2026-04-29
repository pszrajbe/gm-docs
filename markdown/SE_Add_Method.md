# Add (PreferenceSet) Method

### Description

The **Add** method adds a preference to the **PreferenceSet**
collection. The preference can be stored as a session (available only
during the current working session) or a user (available during
subsequent working sessions) preference.

### Syntax

object.**Add(*Name, Value, Storage*)**

### Elements

**object**

Required. The **PreferenceSet** object.

**Name**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the preference to store.

**Value**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The value of the preference to store.

**Storage**

***I/O***: Input ***R/O:*** Required ***DataType:*** Short\
***Description:*** A constant value specifying if the preference is to
be stored as a user preference or as a session preference.

[![](list.gif){border="0" width="12"
height="11"}](SE_untitled00000114.htm) Select to display values for this
argument.

### Remarks
