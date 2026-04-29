# Commit Method

### Description

The **Commit** method commits inserted/edited/deleted features. If a
feature has been edited, the old version of the feature is marked as
retired and can be retrieved later through temporal queries. Deleted
features are simply retired. Features that were locked using the
**Lock** method, but not modified, are discarded. If *Tablename and
FeatureIDList* are not specified, all modified features in the revision
set are committed. If *Tablename* is specified, but not *FeatureIDList*,
all modified features in the specified table are committed.

### Syntax

object.**Commit(*RevisionSetName, TableName, FeatureIDList,
FeatureIDCount, IgnoreConflicts*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the revision set in which to commit the
features.

**TableName**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Optional String containing the table name in which
the features to commit reside.

**FeatureIDList**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Optional array of ID field values that specify which
features to commit. The types supported for the array are long, String,
and Variant (of either long or String). The ID field should be either 1)
the LTT_FEATURE_ID field if the table is secured with the 3 GTM columns,
or 2) the ID field identified as the primary key for this feature in the
GOracleIndexColumns table (listed in GDOSYS.GALIASTABLE) if the table is
secured without the 3 GTM columns.

**FeatureIDCount**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The number of IDs specified in the *FeatureIDList*
array.

**IgnoreConflicts**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Boolean\
***Description:*** Not currently used.

### Remarks

**Commit** can be called on an entire revision set, for all
modifications in a specific table, or for specific modified rows, as
follows:

- To indicate a full revision set commit, specify the revision set name.
- To indicate a partial revision set commit, specify additionally the
  name of the table and optionally a specific list of ID values.

**Note**: Only a \"leaf\" revision set can have a full commit performed.
