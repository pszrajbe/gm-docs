# RetireRevisionSet Procedure

### Description

The **RetireRevisionSet** procedure closes a revision set and sets the
retire date. Any uncommitted data associated with the revision set is
discarded.

### Syntax

**GTM.RetireRevisionSet(*RevisionSetName, AutoCommit*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: Name of the revision set to delete.

**AutoCommit**

***I/O***: Input ***R/O***: Optional ***DataType***: BOOLEAN\
***Description***: Determines if the procedure should call a database
commit or rollback after completing. If *AutoCommit* is set to True, the
procedure calls commit/rollback. If *AutoCommit* is set to False, the
user of the procedure is responsible for calling commit/rollback.
Default value is True.

### Remarks

Only \"leaf\" revision sets can be deleted.
