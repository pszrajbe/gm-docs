# CreateField Method

### Description

The **CreateField** method creates a new GField object.

### Syntax

object.**CreateField(*vName, Type, Size*)**

### Elements

**object**

Required. The **CustomDataPipe** object.

**vName**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: The Name is a unique name for the field. Refer to the
Name property for further information on field names.

**Type**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description:*** The Type specifies the data type for the new GField
object. Refer to the Type property for further information on valid
GField types.

**Size**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description:*** The size specifies the maximum size (in bytes) for a
GField object that contains text or the fixed size of a GField object
that contains text or numeric values. Refer to the Size property for
valid size values.

### Return Value

***DataType***: GField\
***Description:***

### Remarks

After the creating and defining a new GField object, the GFields.Append
method must be used to include the new GField in the collection.
