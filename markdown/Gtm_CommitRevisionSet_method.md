# CommitRevisionSet Procedure

### Description

The **CommitRevisionSet** procedure commits all of the modifications
associated with a particular revision set.

### Syntax

**GTM.CommitRevisionSet(*RevisionSetName, TableName, FeatureIDList,
IgnoreConflicts, LockFeatMode, RemoveRevisionSet*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: The name of the revision set in which to commit the
features.

**TableName**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Table name in which the features to commit reside.
Default value is NULL.

**FeatureIDList**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Optional comma-separated list of ID field values that
specify which features to commit. Default value is NULL. The ID field
should be either 1) the LTT_FEATURE_ID field if the table is secured
with the 3 GTM columns, or 2) the ID field identified as the primary key
for this feature in the GOracleIndexColumns table (listed in
GDOSYS.GALIASTABLE) if the table is secured without the 3 GTM columns.

**IgnoreConflicts**

***I/O***: Input ***R/O***: Optional ***DataType***: Boolean\
***Description***: Not currently used. Default value is True.

**LockFeatMode**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Used only for partial revision set commits, not full
revision set commits. The parameter governs how locked features are
handled during the commit. The valid values for this parameter are:

- 'U' : Unlocks features that have been locked (default value)
- 'I' : Ignores locked features when commiting
- 'R' : Relocks features that are committed

**RemoveRevisionSet**

***I/O***: Input ***R/O***: Optional ***DataType***: Boolean\
***Description***: Indicates whether the revision set that is being
committed in a full revision set should be deleted or not. Typically,
the revision set is closed after a full revision set commit. Default
value is True.

### Remarks

**CommitRevisionSet** can be called on an entire revision set, for all
modifications in a specific table, or for specific modified rows, as
follows:

- To indicate a full revision set commit, specify only the revision set
  name.
- To indicate a partial revision set commit, specify additionally the
  name of the table and, optionally, a specific list of ID values.

**Note**: Only a \"leaf\" revision set can be removed or have a full
commit performed.
