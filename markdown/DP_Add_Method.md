# Add Method

### Description

The **Add** method adds a FieldDefinition to the collection.

### Syntax

object.**Add(*bstrInputName*)**

### Elements

**object**

Required. The **FieldDefinitions** object.

**bstrInputName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

### Return Value

***DataType***: FieldDefinition\
***Description:***

### Remarks

The bstrInputName parameter is the name of the input field from the
InputRecordset. The FieldDefinition object also is passed this field
name, which is used to determine which input field it enhances. This
method checks the uniqueness of the InputName property within the
collection, and if it already exists, this method throws an exception.

The field name is not validated against the input recordset; that is, it
is possible (by design) to provide the name of a field which does not
exist in the input recordset at the time that the field definition is
added.
