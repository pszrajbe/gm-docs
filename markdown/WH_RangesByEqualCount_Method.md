# RangesByEqualCount Method

### Description

The **RangesByEqualCount** method distributes the input records among a
specified number of ranges so that each range contains virtually the
same amount of records. The width of each range varies, depending on the
input value distribution, to accommodate equal record counts. The only
input required for this method is the number of ranges to create.

The **RangesByEqualCount** method returns three arrays. These arrays
contain the starting range values, the ending range values, and the
number of records within each range.

### Syntax

object.**RangesByEqualCount(*psNumberOfRanges, pvMin, pvMax, pvCount*)**

### Elements

**object**

Required. The **StatisticsService** object.

**psNumberOfRanges**

***I/O***: Input ***R/O:*** Required ***DataType:*** Integer\
***Description:*** The number of ranges to generate.

**pvMin**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array containing the minimum value of each range.

**pvMax**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array containing the maximum value of each range.

**pvCount**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array containing the number of records that fall
within each range.

### Remarks

An input recordset and numeric field must be assigned to the
[**Recordset**](WH_Recordset_Property.htm) and
[**AttributeFieldName**](WH_AttributeFieldName_Property.htm) properties,
respectively, before calling this method. Otherwise, an error results.
