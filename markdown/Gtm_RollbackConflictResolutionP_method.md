# RollbackConflictResolution Procedure

### Description

The **RollbackConflictResolution** procedure rolls back all of the
selections made by calls to the **ResolveConflicts** procedure. This
action therefore reverts the features back to being in conflict.

### Syntax

**GTM.RollbackConflictResolution(*RevisionSetName*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: Name of the revision set.

### Remarks

This procedure discards the selections made by the calls to
**ResolveConflicts** and places the revision set back in a state where
it can be used to make more modifications or where it can be committed
or discarded.
