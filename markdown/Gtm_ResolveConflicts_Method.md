# ResolveConflicts Method

### Description

The **ResolveConflicts** method selects the version of a feature that is
in conflict with changes in its parent revision set. A feature will be
in conflict if two or more revision sets modify the feature and then at
least one commits the changes back to the parent revision set. When a
feature in a revision set is in conflict, a successful call to this
procedure is necessary before any modifications to the feature can be
committed.

### Syntax

object.**ResolveConflicts(*RevisionSetName, TableName, FeatureIDList,
FeatureIDCount, VersionToKeep*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of the revision set that contains the features
with conflicts to resolve.

**TableName**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** String that contains the table name in which the
features that conflict reside.

**FeatureIDList**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Optional Long array of ID field values that specify
for which features to resolve conflicts. The types supported for the
array are long, String, and Variant (of either long or String). The ID
field should be either 1) the LTT_FEATURE_ID field if the table is
secured with the 3 GTM columns, or 2) the ID field identified as the
primary key for this feature in the GOracleIndexColumns table (listed in
GDOSYS.GALIASTABLE) if the table is secured without the 3 GTM columns.

**FeatureIDCount**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The number of IDs specified in the *FeatureIDList*
array.

**VersionToKeep**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The version of the feature (BASE, PARENT, CHILD) that
is selected to keep when resolving the conflict. The values for this
parameter are defined in the enum *ConflictVersionToKeepConstants*. The
possible values are:

- *gtmBASE* - Base version (1)
- *gtmParent* - Parent version (2)
- *gtmChild* - Revision set version (3)

### Remarks

This method can be called on all of the features in an entire table, or
for specific rows.

- To resolve all of the conflicts in a given table by choosing the
  version specified in *VersionToKeep*, specify the revision set name
  and the name of the table.
- To resolve a conflict for specific rows in a table, specify
  additionally a specific list of ID values.

After the **ResolveConflicts** method is called, the
**CommitConflictResolution** method must be called to accept the
selection that was made, or the **RollbackConflictResolution** method
must be called to rollback the selections that were made.
