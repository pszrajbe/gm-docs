# CreateRangeClasses Method

### Description

The **CreateRangeClasses** method returns a **GMCollection** of
**ThematicClass** objects that is to be used to classify the legend
entry. This method does not change the **LegendEntry** property.

### Syntax

object.**CreateRangeClasses(*ppCollection, lClassificationTechnique,
lNumberOfClasses, enumAdditionalIncludedItems, vMinValue, vMaxValue,
objColorSchemes, lColorSchemesIndex, enumSortOrder*)**

### Elements

**object**

Required. The **ThematicClassificationService** object.

**ppCollection**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***: Returns a collection of classified objects.

**lClassificationTechnique**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Generates the values. The default value is 2.
Possible values:

- *gmtcsClassifyByEqualCount* - 1 - The field values are distributed
  into ranges such that there are same number of records in each range.
  The range values automatically adjust to distribute the records
  evenly. A sub legend entry is created for every range.
- *gmtcsClassifyByEqualRange* - 2 - The field values are distributed
  into equal number of ranges. The records, most likely, are distributed
  unevenly into equal ranges. A sub legend entry is created for every
  range.
- *gmtcsClassifyByStandardDeviation* - 3 - The standard deviation of all
  values is calculated and applied to the specified number of ranges. A
  sub legend entry is created for every range.
- *gmtcsClassifyByCustomEqualRange* - 4 - The field values are
  distributed into an equal number of ranges using the specified minimum
  and maximum values. The *vMinValue* and *vMaxValue* parameters must be
  specified for this classification technique. All the ranges generated
  are automatically assigned the same range of values.

**lNumberOfClasses**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Specifies the number of classes to create. The number
of classes actually created may be different from the input number. The
default value is 4.

**enumAdditionalIncludedItems**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: If not supplied, the default value is
*gmtcsIncludeOthers*. Whether user supplied or defaulted, the others
group will have displayable turned off. Possible bit mask values:

- *gmtcsIncludeNone* - 0 - no additional items are included.
- *gmtcsIncludeOthers* - 1 - specifies that a sub legend entry is
  created for all the records in the input recordset that do not fall
  into any of the classes defined by the classification technique. The
  other bucket also includes NULL values.

**vMinValue**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Required to be set when the
*lClassificationTechnique* parameter is set to
*gmtcsClassifyByCustomEqualRange*. If the *lClassificationTechnique* is
set to *gmtcsClassifyByCustomEqualRange*, these parameters are required
and are the minimum and maximum value of the first and last range,
respectively.

**vMaxValue**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: See description for *vMinValue*.

**objColorSchemes**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Specifies a **ColorSchemes** collection object that
is used to set the colors of the style objects associated with the sub
legend entry objects. Specifying a **ColorSchemes** collection is
optional.

**lColorSchemesIndex**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Specifies which **ColorScheme** object within the
**ColorSchemes** collection to use for the legend entry\'s style. The
parameter is optional and goes logically with the *objColorSchemesIndex*
parameter. If either the *objColorSchemes* or the *lColorSchemesIndex*
parameter is not specified, no color is applied to the Style of the
thematic class objects; they carry the color of the **LegendEntry**
object\'s Style itself.

**enumSortOrder**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Possible enum values (default value is
*gmtcsSortAscending*):

- *gmtcsSortAscending* - 1 - The sub legend entries are created in
  ascending numeric order (lowest value to highest value)
- *gmtcsSortDescending* - 2 - The sub legend entries are created in
  descending numeric order

### Return Type

***DataType***:**GMCollection**\
***Description***: The **GMCollection** holds a collection of
**ThematicClass** objects.

### Remarks

The **AttributeFieldNames** and **LegendEntry** properties must be set
before calling this method.

The **ThematicClass** object with a **ClassType** value of *gmtcctRange*
has its **Title** property set with the min and max values of the range,
separated by \' to \'. For example, \"100 to 200.\" The
**ThematicClass** object with a **ClassType** value of *gmtcctOther* has
the **Title** set as \"Other.\"
