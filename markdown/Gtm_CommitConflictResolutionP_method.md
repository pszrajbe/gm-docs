# CommitConflictResolution Procedure

### Description

The **CommitConflictResolution** procedure accepts the selections made
by calls to the **ResolveConflicts** procedure and makes them permanent.

### Syntax

**GTM.CommitConflictResolution(*RevisionSetName*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: Name of the revision set.

### Remarks

This procedure accepts the selections made by the calls to
**ResolveConflicts**, and places the revision set back in a state where
it can be used to make more modifications, or where it can be committed
or discarded.
