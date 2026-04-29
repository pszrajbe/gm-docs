# SetMultiRevisionSets Method

### Description

The **SetMultiRevisionSets** method sets the list of revision set names
to be used to define the versions of the features visible in the
*table*\_MW view. The *table*\_MW view is created when a table is
secured and contains a single version of each feature. The version of
the feature in the view would be the committed version unless it has
been modified by one of the revision sets in the list, in which case it
would be the modified version.

### Syntax

object.**SetMultiRevisionSets(*RevisionSets, NumRevisionSets*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSets**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** An array of strings that contain the names of the
revision sets to expose through the view.

**NumRevisionSets**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of revision sets being passed in.

### Remarks

Calling the **SetMultiRevisionSets** method with 0 as the number of
revision sets clears the list of revision sets defining the tableName_MW
view. The view will subsequently show only the current committed data.
When setting the number of revision sets to 0, the *RevisionSets*
parameter can be omitted.
