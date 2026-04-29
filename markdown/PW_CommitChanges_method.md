# CommitChanges Method

### Description

The **CommitChanges** method writes all of the changes that were made to
persistent objects in this session to the persistent storage. This is an
incremental update.

### Syntax

object.**CommitChanges(*vbDeleteOrphans*)**

### Elements

**object**

Required. The **GPersistMgr** interface.

**vbDeleteOrphans**

***I/O***: Input ***R/O***: Optional ***DataType***: Boolean\
***Description***: Indicates whether orphan objects should be deleted.
Note that users could have views set up on tables, so orphans could be
valid. The default value is False.

### Return Value

***DataType***: Boolean\
***Description***: If True, some information needed to be posted to the
metadata storage.

### Remarks
