# ValidateInputs Method

### Description

The **ValidateInputs** method returns with no error if the inputs to the
service object are valid in the context of the pipe. It throws an
exception if the inputs could not yield a valid pipe. The method takes
as input the input recordset of the **CustomFilterPipe**.

### Syntax

ObjectInterface.**ValidateInputs(*InputRecordset*)**

### Elements

**object**

Required. The **IGMCustomFilterService** interface.

**InputRecordset**

***I/O***: Input ***R/O***: Required ***DataType***: GRecordset\
***Description:***

### Return Value

None

### Remarks

The **ValidateInputs** method lets the user-defined service object
validate its inputs. An exception must be thrown if the inputs are
invalid.
