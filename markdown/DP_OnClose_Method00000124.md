# OnClose Method

### Description

The **OnClose** method is called when the input recordset is closed. At
this point, the service object should release any cached information
that is associated with the input recordset.

### Syntax

ObjectInterface.**OnClose()**

### Elements

**object**

Required. The **IGMCustomFilterService** interface.

### Return Value

None

### Remarks

The purpose of the **OnClose** method is to clean up any data associated
with the input recordset. It will throw an exception if the object fails
to clean up its data.
