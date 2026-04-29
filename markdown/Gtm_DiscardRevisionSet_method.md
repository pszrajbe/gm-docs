# DiscardRevisionSet Procedure

### Description

The **DiscardRevisionSet** procedure discards all of the modifications
associated with a particular revision set.

### Syntax

**GTM.DiscardRevisionSet(*RevisionSetName, TableName, FeatureIDList,
AutoCommit*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: The name of the revision set in which to discard the
features.

**TableName**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Table name in which the features to discard reside.
Default value is NULL.

**FeatureIDList**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Optional comma-separated list of ID field values that
specify which features to discard. Default value is NULL. The ID field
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

**DiscardRevisionSet** can be called on an entire revision set, for all
modifications in a specific table, or for specific modified rows, as
follows:

- To indicate a full revision set discard, specify the revision set
  name.
- To indicate a partial revision set discard, specify additionally the
  name of the table and, optionally, a specific list of ID values.

**Note**: A full revision-set discard can only be performed on a
\"leaf\" revision set.
