# RefreshAutoIncrSequence Method

### Description

The **RefreshAutoIncrSequence** method notifies the data server that the
sequencing for the *AutoIncr* field needs to be refreshed. It is
typically called after a series of explicit updates have been made to
the *AutoIncr* field.

### Syntax

object.**RefreshAutoIncrSequence( )**

### Elements

**object**

Required. The **AutoIncrSequence** interface.

### Remarks

The data server automatically determines the next *AutoIncr* value for
the field, which will typically be 1 more than the maximum value of this
field in the underlying database.
