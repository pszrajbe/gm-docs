# ResolveConflicts Procedure

### Description

The **ResolveConflicts** procedure selects the version of a feature that
is in conflict with changes in its parent revision set. A feature will
be in conflict if two or more revision sets modify the feature and then
at least one commits the changes back to the parent revision set. When a
feature in a revision set is in conflict, a successful call to this
procedure is necessary before any modifications to the feature can be
committed.

### Syntax

**GTM.ResolveConflicts(*RevisionSetName, TableName, FeatureIDList,
VersionToKeep, AutoCommit*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: The name of the revision set that contains the
features that have conflicts to resolve.

**TableName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: The string that contains the table name in which the
features that conflict reside.

**FeatureIDList**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Optional comma-separated list of ID field values that
specify for which features to resolve conflicts. The ID field should be
either 1) the LTT_FEATURE_ID field if the table is secured with the 3
GTM columns, or 2) the ID field identified as the primary key for this
feature in the GOracleIndexColumns table (listed in GDOSYS.GALIASTABLE)
if the table is secured without the 3 GTM columns.

**VersionToKeep**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: The version of the feature (BASE, PARENT, CHILD) that
is selected to keep when resolving the conflict. The possible values
are:

- \'BASE\' - Base version
- \'PARENT\' - Parent version
- \'CHILD\' - Revision set version

**AutoCommit**

***I/O***: Input ***R/O***: Optional ***DataType***: BOOLEAN\
***Description***: Determines if the procedure should call a database
commit or rollback after completing. If *AutoCommit* is set to True, the
procedure will call commit/rollback. If *AutoCommit* is set to False,
the user of the procedure will be responsible for calling
commit/rollback. The default value is True.

### Remarks

This procedure can be called on all the features in an entire table, or
for specific rows, as follows:

- To resolve all the conflicts in a given table choosing the version
  specified in *VersionToKeep*, specify the revision set name and the
  name of the table.
- To resolve a conflict for specific rows in a table, specify
  additionally a specific list of ID values.

After the **ResolveConflicts** procedure is called, the
**CommitConflictResolution** procedure must be called to accept the
selection that was made, or, the **RollbackConflictResolution**
procedure must be called to rollback the selections that were made.
