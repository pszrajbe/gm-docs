# CreateField Method

### Description

The **CreateField** method is used to create new fields on the output
recordset of the **CustomFieldsPipe**. The **IGMCustomField** interface
is passed as a parameter to the **SetupFields** method of the
**IGMCustomFieldsService** interface. The fields created by the
**CreateField** method are flagged as read-only. The other properties of
the field---**Name**, **Type**, **SubType** and
**CoordinateSystemExtension**---can be set by using the returned
**GField** object. The **Name** property must be unique within the
fields collection of the recordset. The **Type** and **Subtype**
properties are standard **GField** properties that allow the method to
set default extend properties based on these values. The
**CoordinateSystemExtension** property simplifies the process of setting
an extension on a newly created geometry field by allowing the user to
pass an extension off of one of the input fields, which sets the
*CSGUID* and *Extension* on the newly created field.

### Syntax

ObjectInterface.**CreateField(*Name, Type, SubType,
CoordinateSystemExtension*)**

### Elements

**object**

Required. The **IGMCustomField** interface.

**Name**

***I/O***: Output ***R/O***: Required ***DataType***: String\
***Description***: Unique field name

**Type**

***I/O***: Output ***R/O***: Required ***DataType***: Integer\
***Description:*** GDO field type

**SubType**

***I/O***: **** Output ***R/O***: **** Required for spatial types
***DataType***: Variant\
***Description:*** GDO field subtype

**CoordinateSystemExtension**

***I/O***: **** Output ***R/O***: **** Optional ***DataType***: ****
Variant\
***Description:*** Coordinate system recordset

### Return Value

***DataType***: GField\
***Description:***

### Remarks

Default extended properties will be assigned to the field based on the
type set. An exception will be thrown if the name is invalid or already
exists. An exception will also be thrown if the Type, SubType, and/or
CoordinateSystemExtension are invalid.
