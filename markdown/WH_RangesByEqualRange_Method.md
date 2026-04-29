# RangesByEqualRange Method

### Description

The **RangesByEqualRange** method distributes the input values so that
each range has the same width of values. In most cases, the record count
within each range is unequal.

The **RangesByEqualRange** method requires three inputs. The first input
is the number of ranges to create. The other inputs are the starting and
ending values between which to generate the ranges. These values can be
the minimum and maximum values in the numeric column or be
user-specified values. This method calculates the range width by
dividing the total range between the starting and ending values by the
number of ranges to create.

The **RangesByEqualRange** method returns three arrays. These arrays
contain the starting range values, the ending range values, and the
number of records within each range.

### Syntax

object.**RangesByEqualRange(*psNumberOfRanges, vStartValue, vEndValue,
pvMin, pvMax, pvCount*)**

### Elements

**object**

Required. The **StatisticsService** object.

**psNumberOfRanges**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Integer\
***Description:*** The number of ranges to generate

**vStartValue**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:***

**vEndValue**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:***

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
