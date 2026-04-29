# GetValue Method

### Description

The **GetValue** method returns the value of the named preference. This
method also determines if the specified preference exists as the
specified storage type by returning a Boolean value. If the return value
is **True**, the preference exists.

### Syntax

object.**GetValue(*Name, Value, Storage*)**

### Elements

**object**

Required. The **PreferenceSet** object.

**Name**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the preference on which to search for a
value in the preference set.

**Value**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** If the specified preference and storage type are
found, this argument returns the currently stored value.

**Storage**

***I/O***: Input ***R/O:*** Required ***DataType:*** Short\
***Description:*** A constant value specifying the corresponding
preference storage type on which to search.

[![](list.gif){border="0" width="12"
height="11"}](SE_untitled00000114.htm) Select to display values for this
argument.

### Return Value

***DataType:*** Boolean\
***Description:*** The return value of this method is **True** if the
named preference is of the specified storage type and it exists in the
preference set.

### Remarks
