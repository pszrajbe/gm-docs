# RefreshRevisionSet Procedure

### Description

The **RefreshRevisionSet** procedure refreshes an optimistic revision
set that was not automatically refreshed. The procedure applies any
non-conflicting changes in its parent revision set that have been
committed by other revision sets since this revision set was created or
refreshed.

### Syntax

**GTM.RefreshRevisionSet(*RevisionSetName, TableName, AutoCommit*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: Name of the revision set that contains the features
to refresh.

**TableName**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Optional string that contains the table name to
refresh.

**AutoCommit**

***I/O***: Input ***R/O***: Optional ***DataType***: BOOLEAN\
***Description***: Determines if the procedure should call a database
commit or a rollback after completing. If *AutoCommit* is set to True,
the procedure calls commit or rollback. If *AutoCommit* is set to False,
the user of the procedure is responsible for calling commit or rollback.
The default value is True.

### Remarks

This procedure updates the base versions of the features that are
refreshed. The new base versions are the parent revision set versions of
the features that were brought into the revision set.
