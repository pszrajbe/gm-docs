# BeginConflictResolution Procedure

### Description

The **BeginConflictResolution** procedure is used to start a conflict
resolution session for the given revision set. This is needed to resolve
conflicts that arise when the same features have been edited by multiple
revision sets and another revision set commits the modifications back to
a revision set\'s parent revision set.

### Syntax

**GTM.BeginConflictResolution(*RevisionSetName*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: Name of the revision set.

### Remarks

This procedure places the revision set in a state where only conflict
resolution can occur. The revision set will not be available for
committing or discarding until **CommitConflictResolution** or
**RollbackConflictResolution** is called.
