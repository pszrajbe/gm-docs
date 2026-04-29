# EvaluateRecord Method

### Description

The **EvaluateRecord** method is the central method of this service, and
should be called each time a row in the input recordset is evaluated for
inclusion in the output recordset.

### Syntax

ObjectInterface.**EvaluateRecord(*InputRecordset*)**

### Elements

**object**

Required. The **IGMCustomFilterService** interface.

**InputRecordset**

***I/O***: Input ***R/O***: Required ***DataType***: GRecordset\
***Description:***

### Return Value

***DataType***: Boolean\
***Description:*** Returns *VARIANT_TRUE* if the row should be included
in the output recordset, and *VARIANT_FALSE* if the record should be
filtered from the output recordset.

### Remarks

The **EvaluateRecord** method allows the service object to filter its
data. If the process of subsetting the rows fails, then an exception is
thrown. The record to be evaluated is always the active record in the
**InputRecordset**.
