# EditValidTimeRange Method

### Description

The **EditValidTimeRange** method lets you interactively set the Valid
Time start and/or end dates for a list of features. The method can be
used to modify just the start date, just the end date, or both, for a
set of features.

See the [**Transaction
Object**](Gtm_GeoMediaTransactionManager_Objec.htm) for more information
about *Valid Time*.

### Syntax

object.**EditValidTimeRange(*RevisionSet, TableName, FeatureIDList,
FeatureIDCount, ValidFromDate, ValidUntilMode, ValidUntilDate*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the revision set to use when editing the
Valid Time start and end dates for the features.

**TableName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** String that contains the table name in which the
features being edited reside.

**FeatureIDList**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** Array of ID field values that specify which features
to edit. The types supported for the array are long, String, and Variant
(of either long or String). The ID field should be either 1) the
LTT_FEATURE_ID field if the table is secured with the 3 GTM columns, or
2) the ID field identified as the primary key for this feature in the
GOracleIndexColumns table (listed in GDOSYS.GALIASTABLE) if the table is
secured without the 3 GTM columns.

**FeatureIDCount**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** Long value that indicates the number of IDs that are
specified in the *FeatureIDList* array.

**ValidFromDate**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Optional date value used to update the start date of
a feature\'s Valid Time range. If this parameter is not specified, the
start date for the feature is not modified.

**ValidUntilMode**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Long\
***Description:*** Optional long that indicates whether the end date for
the feature\'s Valid Time range is set to a user-specified date or is
set to blank. A blank end date means that the feature\'s end date is not
specified until the feature is subsequently modified. If this parameter
is not specified, the end date for the features are not modified. See
[ValidTimeConstants](Gtm_ValidTimeConstants.htm) for a list of values.

**ValidUntilDate**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Date parameter that specifies the end date for the
Valid Time range. This parameter must be populated if the
*ValidUntilMode* is set to *gtmValidUntilSpecifiedDate*.
