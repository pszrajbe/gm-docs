# DisableTransactions Property

### Description

The **DisableTransactions** property disables transaction processing in
this service.

### Syntax

object.**DisableTransactions**

### Elements

**object**

Required. The **OutputToTableService** object.

### DataType

Read/write Boolean

### Remarks

This property is optional and has a default value of False.

If property value is False then this service does the normal transaction
processing including using the commit interval defined.

If property value is True then this service does not make any
transaction calls on the GDatabase object, i.e. BeginTrans(),
CommitTrans(), Rollback(), and the commit interval is ignored. The user
of this service is responsible for handling any transactions. If the
user does not specify any transactions then this service will operate in
autocommit mode.
