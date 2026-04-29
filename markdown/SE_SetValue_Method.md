# SetValue Method

### Description

The **SetValue** method assigns a new value to an existing preference.

### Syntax

object.**SetValue(*Name, Value, Storage*)**

### Elements

**object**

Required. The **PreferenceSet** object.

**Name**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the preference to modify.

**Value**

***I/O***: Input/ ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The value of the preference.

**Storage**

***I/O***: Input ***R/O:*** Required ***DataType:*** Short\
***Description:*** A constant value specifying if the preference storage
type.

[![](list.gif){border="0" width="12"
height="11"}](SE_untitled00000114.htm) Select to display values for this
argument.

### Remarks

The preference specified by the *Name* argument must exist as the
storage type (specified by the *Storage* argument) before using the
**SetValue** method. Typically, the **GetValue** method is used to
determine if the preference exists before calling the **SetValue**
method.
