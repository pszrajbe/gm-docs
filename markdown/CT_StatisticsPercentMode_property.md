# StatisticsPercentMode Property

### Description

The **StatisticsPercentMode** property indicates whether the percentage
of the record count should be displayed in the legend view control. This
value only applies when the legend entry has an attribute filter
property set.

### Syntax

object.**StatisticsPercentMode**

### Elements

**object**

Required. The **GMLegendView** control.

### DataType

Read-Write *LegendStatisticsConstants*

### Remarks

The valid values for this property are as follows:

- *gmlcNone* - 0 (Default)
- *gmlcAll* - 3

The *gmlcNone* option indicates that no percent value is displayed for
the legend entries in the control. The *gmlcAll* option indicates that a
percent value is displayed for each legend entry in the control. See
[StatisticsCountMode](CT_StatisticsCountMode_property.htm) property for
format details.
