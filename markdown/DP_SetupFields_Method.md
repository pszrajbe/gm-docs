# SetupFields Method

### Description

The **SetupFields** method creates any metadata for the output recordset
for the purpose of creating the new fields for the service object to
add. The method takes as input an input recordset, an output recordset,
and a special object for field creation. The extended properties on the
newly created fields and on the output recordset are editable at this
point. The object that is passed in has a single method called
*AddReadOnlyField*, which returns a GField object associated with the
output recordset. You can call this method repeatedly to add multiple
fields. The field has only one attribute set (the **Updatable** property
is set to *False*). The service object must define the name and type of
the newly created GField. (More properties than these two may be
required, but this is left to the service.)

### Syntax

ObjectInterface.**SetupFields(*InputRecordset, OutputRecordset,
CustomFieldInterface*)**

### Elements

**object**

Required. The **IGMCustomFieldsService** interface.

**InputRecordset**

***I/O***: Input ***R/O***: Required ***DataType***: GRecordset\
***Description***:

**OutputRecordset**

***I/O***: Input ***R/O***: Required ***DataType***: GRecordset\
***Description:***

**CustomFieldInterface**

***I/O***: Input ***R/O***: Required ***DataType***: IGMCustomField\
***Description:***

### Return Value

None

### Remarks

In addition to creating metadata, this method can also be used to keep
information in the service, such as the fields of the input recordset
that will be used in later calculations. If the process of creating
fields and their metadata fails, an exception must be thrown.
