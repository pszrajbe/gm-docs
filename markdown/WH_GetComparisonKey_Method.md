# GetComparisonKey Method

### Description

The **GetComparisonKey** method returns a string (a comparison key) for
the current record. The comparison key is typically used to determine if
the record exists in another recordset.

### Syntax

object.**GetComparisonKey**

### Elements

**object**

Required. The **EqualityExtension** object.

### Return Value

***DataType:*** String\
***Description:*** The comparison key string.

### Remarks

The comparison key is for the current record. Therefore, position the
pointer to the desired record before using the **GetComparisonKey**
method.
