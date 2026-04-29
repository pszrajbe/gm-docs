# CommitConflictResolution Method

### Description

The **CommitConflictResolution** method accepts the selections that were
made by calls to the **ResolveConflicts** method, and makes them
permanent.

### Syntax

object.**CommitConflictResolution(*RevisionSetName*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of the revision set.

### Remarks

This method accepts the selections made by the calls to
**ResolveConflicts**, and places the revision set back in a state where
it can be used to make more modifcations, or where it can be committed
or discarded.
