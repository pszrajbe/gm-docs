# CreateUniqueValueClasses Method

### Description

The **CreateUniqueValueClasses** method returns a **GMCollection** of
**ThematicClass** objects that is to be used to classify the legend
entry. This method does not change the **LegendEntry** property.

### Syntax

object.**CreateUniqueValueClasses(*lClassificationTechnique,
enumAdditionalIncludedItems, objColorSchemes, lColorSchemesIndex,
enumSortOrder*)**

### Elements

**object**

Required. The **ThematicClassificationService** object.

**ppCollection**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***: Returns a collection of classified objects.

**lClassificationTechnique**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Generates the values. Currently, must be set to the
following value:

- *gmtcsClassifyByDataValues* - 1 - The field values are used to
  determine the classes. A sub legend entry is created for each unique
  value.

**enumAdditionalIncludedItems**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Must be set with one of the following bit mask
values:

- *gmtcsIncludeNone* - 0 - No additional items are included.
- *gmtcsIncludeOthers* - 1 - A sub legend entry is created for all of
  the records in the input recordset that do not fall into any of the
  classes defined by the classification technique. The *Others* bucket
  also includes NULL values.

If not supplied, the default value is *gmtcsIncludeOthers*. Whether user
supplied or defaulted, the *Others* group has displayable turned off.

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
parameter is optional and goes logically with the *objColorSchemems*
parameter. If either the *objColorSchemes* collection or the
*lColorSchemesIndex* is not specified, no color is applied to the Style
of the thematic class objects; they carry the color of the
**LegendEntry** object\'s Style itself.

**enumSortOrder**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Must be set with one of the following enum values:

- *gmtcsSortAscending* - 1 - The sub legend entries are created in
  ascending numeric order (lowest value to highest value, and the
  default value)
- *gmtcsSortDescending* - 2 - The sub legend entries are created in
  descending numeric order

### Return Type

***DataType***:**GMCollection**\
***Description***: The **GMCollection** holds a collection of
**ThematicClass** objects.

### Remarks

The **AttributeFieldNames** and **LegendEntry** properties must be set
before calling this method.

The **ThematicClass** object with a **ClassType** value of
*gmtcctVuniqueValue* will have its **Title** property set with the
unique value represented by the **Class** property, for example,
\"Alabama.\" The **ThematicClass** object with a **ClassType** value of
*gmtcctOther* will have the **Title** set as \"Other.\"
