# CreateField Method

### Description

The **CreateField** method creates a new
[**GField**](GD_GField_Object.htm) object.

### Syntax

object.**CreateField(*Name,*** ***Type,*** ***Size*)**

### Elements

**object**

Required. The **GTableDef** or **GIndex** object.

**Name**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** A unique name for the field. Refer to the
[**Name**](GD_Name_Property.htm) property for further information on
field names.

**Type**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Specifies the data type for the new **GField**
object. Refer to the [**Type**](GD_Type_Property00000095.htm) property
for further information on valid GField types.

[![](list.gif){border="0" width="12"
height="11"}](GD_untitled00000110.htm) Select to display values for this
argument.

**Size**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Specifies the maximum size (in bytes) for a
**GField** object that contains text or the fixed size of a **GField**
object that contains text or numeric values. Refer to the
[**Size**](GD_Size_Property.htm) property for valid size values.

### Return Value

***DataType:*** Object\
***Description:*** A **GField** object.

### Remarks

After the creating and defining a new **GField** object, the
**GFields.Append** method must be used to include the new GField in the
collection.
