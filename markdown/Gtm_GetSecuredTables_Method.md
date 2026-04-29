# GetSecuredTables Method

### Description

The **GetSecuredTables** method returns an array of names that represent
tables that have been secured for Long Term Transactions by the GTM
Administration process.

### Syntax

object.**GetSecuredTables( )**

### Elements

**object**

Required. The **Transaction** object.

### Return Value

***DataType***: Variant\
***Description:*** An array of strings that contain the fully qualified
(owner.tablename) names of the tables that have been secured.

### Remarks

Use *UBound* and *LBound* to obtain the upper and lower bounds of the
array. See the example.
