# CustomFilterPipe Object

### Description

The **CustomFilterPipe** object lets you define a filter to subset the
rows of the input recordset. The input to the **CustomFilterPipe**
object is one recordset and a user-defined *CustomFilterService* object
(the "service object") with a specified interface (the
**IGMCustomFilterService** interface). The input recordset is used as a
building block for the output recordset, and all fields on the input
recordset get carried to the output recordset. The result is an output
recordset that contains a subset of the records of the original input
recordset.

### Remarks
