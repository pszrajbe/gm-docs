# GetFields Method

### Description

The **GetFields** method returns an array of field names for the table
specified by the **TableName** property.

### Syntax

object.**GetFields(*lFieldMask, vFields*)**

### Elements

**object**

Required. The **MetaDataService** object.

**lFieldMask**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** Each bit represents the type of field to include in
the output array. A mask of zero will return all fields.

[![](list.gif){border="0" width="12"
height="11"}](SE_untitled00000076.htm) Select to display values for this
argument.

**vFields**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of field names for the specified table.

### Remarks
