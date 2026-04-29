# BeginConflictResolution Method

### Description

The **BeginConflictResolution** method starts a conflict resolution
session for the given revision set. This is needed to resolve conflicts
that arise when the same features have been edited by multiple revision
sets, and another revision set commits the modifications back to a
revision set\'s parent revision set.

### Syntax

object.**BeginConflictResolution(*RevisionSetName*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of the revision set.

### Remarks

When this method is called, the revision set is placed in a state where
only conflict resolution can occur. The revision set will not be
available for committing or discarding until the
**CommitConflictResolution** or **RollbackConflictResolution** method is
called.
