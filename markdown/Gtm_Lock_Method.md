# Lock Method

### Description

The **Lock** method locks the specified features so that only the
locking revision set is allowed to modify them.

### Syntax

object.**Lock(*RevisionSetName, TableName, FeatureIDList,
FeatureIDCount*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the revision set in which to lock the
features.

**TableName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** String that contains the table name in which the
features to lock reside.

**FeatureIDList**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Optional Long array of ID field values that specify
which features to lock. The types supported for the array are long,
String, and Variant (of either long or String). The ID field should be
either 1) the LTT_FEATURE_ID field if the table is secured with the 3
GTM columns, or 2) the ID field identified as the primary key for this
feature in the GOracleIndexColumns table (listed in GDOSYS.GALIASTABLE)
if the table is secured without the 3 GTM columns.

**FeatureIDCount**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The number of IDs specified in the *FeatureIDList*
array.

### Remarks

**Lock** can be called on all the features in an entire table or for
specific rows, as follows:

- To lock all the rows in an entire table, specify the revision set name
  and the name of the table.
- To lock specific rows in a table, specify additionally a specific list
  of ID values.
