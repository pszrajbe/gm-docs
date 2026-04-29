# PopulateField Method

### Description

The **PopulateField** method populates the newly added fields with data.
All fields added in the **SetupFields** method must be populated; they
cannot be considered to be empty by default. The inputs to the
**PopulateField** method are the input recordset, the output recordset,
and the field to be populated. The input recordset and output recordset
will be on the appropriate rows. It is left to the service object to
decide how the data in the field gets populated.

### Syntax

ObjectInterface.**PopulateField(*InputRecordset, OutputRecordset,
AddedField*)**

### Elements

**object**

Required. The **IGMCustomFieldsService** interface.

**InputRecordset**

***I/O***: Input ***R/O***: Required ***DataType***: GRecordset\
***Description***:

**OutputRecordset**

***I/O***: Input ***R/O***: Required ***DataType***: GRecordset\
***Description:***

**AddedField**

***I/O***: Input ***R/O***: Required ***DataType***: GField\
***Description:***

### Return Value

None

### Remarks

If more than one field will be populated and the calculations for
populating those fields are redundant, you can populate all the added
fields in a single call to this method. If the fields have already been
populated, the method will not be called again for the other fields of
the current row. If the process of populating the fields fails, an
exception must be thrown.
