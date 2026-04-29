# RangesByStandardDeviation Method

### Description

The **RangesByStandardDeviation** method distributes the input values
based on applying a standard deviation on each side of the bell curve
multiple times. In most cases the record count within each range is
unequal. The only input required for this method is the number of ranges
to create.

The **RangesByStandardDeviation** method returns three arrays. These
arrays contain the starting range values, the ending range values, and
the number of records within each range.

### Syntax

object.**RangesByStandardDeviation(*psNumberOfRanges, pvMin, pvMax,
pvCount*)**

### Elements

**object**

Required. The **StatisticsService** object.

**psNumberOfRanges**

***I/O***: Input ***R/O:*** Required ***DataType:*** Integer\
***Description:*** The number of ranges to generate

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
