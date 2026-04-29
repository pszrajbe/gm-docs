# GetBookmarkFromComparisonKey Method

### Description

The **GetBookmarkFromComparisonKey** method returns the bookmark of the
record with the specified comparison key.

### Syntax

object.**GetBookmarkFromComparisonKey(*ComparisonKey*)**

### Elements

**object**

Required. The **EqualityExtension** object.

**ComparisonKey**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The comparison key used to locate the record.

### Return Value

***DataType:*** Variant\
***Description:*** The bookmark of the record matching the comparison
key. If no matching record is found, this method returns an error.

### Remarks

The **GetBookmarkFromComparisonKey** method returns the bookmark of the
active record. Therefore, position the recordset point to the desired
record before using the **GetBookmarkFromComparisonKey** method.
