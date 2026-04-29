# Discard Method

### Description

The **Discard** method restores all modified features in the input
revision set to their original states. New features are deleted. Any
features locked by the **Lock** method are unlocked. If *TableName* and
*FeatureIDList* are not specified, all locked or modified features in
the revision set are discarded. If *TableName* is specified, but no
*FeatureIDList* is specified, all locked or modified features in the
specified table are discarded.

### Syntax

object.**Discard(*RevisionSetName, TableName, FeatureIDList,
FeatureIDCount*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the revision set in which to discard the
features.

**TableName**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Optional String containing the table name in which
the features to discard reside.

**FeatureIDList**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Optional array of ID field values that specify which
features to discard. The types supported for the array are long, String,
and Variant (of either long or String). The ID field should be either 1)
the LTT_FEATURE_ID field if the table is secured with the 3 GTM columns,
or 2) the ID field identified as the primary key for this feature in the
GOracleIndexColumns table (listed in GDOSYS.GALIASTABLE) if the table is
secured without the 3 GTM columns.

**FeatureIDCount**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The number of IDs specified in the *FeatureIDList*
array.

### Remarks

**Discard** can be called on an entire revision set, for all
modifications in a specific table, or for specific modified rows, as
follows:

- To indicate a full revision set discard, specify the revision set
  name.
- To indicate a partial revision set discard, specify additionally the
  name of the table and, optionally, a specific list of ID values.

**Note**: A full revision set discard can only be performed on a
\"leaf\" revision set.
