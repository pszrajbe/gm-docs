# SetFieldExtension Method

### Description

The **SetFieldExtension** method sets the extension for the added field.

### Syntax

object.**SetFieldExtension(*\*pAddedField, bstrName, \*pExtension*)**

### Elements

**object**

Required. The **CustomDataPipe** object.

**\*pAddedField**

***I/O***: Input ***R/O***: Required ***DataType***: GField\
***Description***:

**bstrName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description:***

**\*pExtension**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description:***

### Return Value

***DataType***: None\
***Description:***

### Remarks

The purpose of this method is to be able to set the extension on a
specific field. The current implementation supports only the
"CoordSystem" extension. The extension that has been set by this method
is not referenced, but is cloned. Passed extension can be GRecordset
representing one row from database specified CoordSystem data, as well
as CoordSystem object itself that is converted into GRecordset.
