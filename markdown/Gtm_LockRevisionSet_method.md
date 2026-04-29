# LockRevisionSet Procedure

### Description

The **LockRevisionSet** procedure locks all of the records in the input
table or the rows specified by the list of ID values and associates them
with the input revision set.

### Syntax

**GTM.LockRevisionSet(*RevisionSetName, TableName, FeatureIDList,
AutoCommit*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: The name of the revision set in which to lock the
features.

**TableName**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Optional String containing the table name in which
the features to lock reside.

**FeatureIDList**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Optional comma-separated list of ID field values that
specify which features to lock. Default value is NULL. The ID field
should be either 1) the LTT_FEATURE_ID field if the table is secured
with the 3 GTM columns, or 2) the ID field identified as the primary key
for this feature in the GOracleIndexColumns table (listed in
GDOSYS.GALIASTABLE) if the table is secured without the 3 GTM columns.

**AutoCommit**

***I/O***: Input ***R/O***: Optional ***DataType***: Boolean\
***Description***: Determines if the procedure should call a database
commit or rollback after completing. If *AutoCommit* is set to True, the
procedure calls commit/rollback. If *AutoCommit* is set to False, the
user of the procedure is responsible for calling commit/rollback.
Default value is True.

### Remarks

**LockRevisionSet** can be called on all of the features in an entire
table, or for specific rows, as follows:

- To lock all of the rows in an entire table, specify the revision set
  name and the name of the table.
- To lock specific rows in a table, specify additionally a specific list
  of ID values.
