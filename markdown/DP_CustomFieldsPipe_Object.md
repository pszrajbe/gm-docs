# CustomFieldsPipe Object

### Description

The **CustomFieldsPipe** object lets you define new fields and the
content of those fields. The input to the **CustomFieldsPipe** object is
one recordset and a user-defined *CustomFieldsService* object (the
"service object") with a specified interface (the
**IGMCustomFieldsService** interface). The input recordset is used as a
building block for the output recordset, and all fields on the input
recordset get carried to the output recordset. The result is an output
recordset that contains all the input recordset records along with the
additional fields added by the service object with their calculated
values.

The **CustomFieldPipe** object also has a dispatch interface called
**IGMCustomField** that lets you create additional fields on the output
recordset. The fields are created using the **IGMCustomFieldsService's**
**SetupFields** method. This method is passed the **IGMCustomField**
interface, which contains a method for field creation.

### Remarks
