# StatisticsCountMode Property

### Description

The **StatisticsCountMode** property indicates whether or not the count
statistics for each legend entry are displayed, and also which count
statistics item should be displayed.

### Syntax

object.**StatisticsCountMode**

### Elements

**object**

Required. The **GMLegendView** control.

### DataType

Read-Write *LegendStatisticsConstants*

### Remarks

The valid values for this property are as follows:

- *gmlcNone* - 0 - No count value is displayed for the legend entries in
  the control
- *gmlcGeometryCount* - 1 - The count of the geometry is displayed
- *gmlcRecordCount* - 2 - The count of the records is displayed
- *gmlcAll* - 3 - Both the geometry count and the record count is
  displayed

The format of the displayed statistics is one of the following:

*\<key\> \<title\>*\
*\<key\> \<title\> (\<geometry_count\>)*\
*\<key\> \<title\> (\<record_count\>)\*
*\<key\> \<title\> (\<geometry_count\> / \<record_count\>)*\
*\<key\> \<title\> (\<geometry_count\> / \<percent_of_record_count\>%)*\
*\<key\> \<title\> (\<record_count\> / \<percent_of_record_count\>%)*\
*\<key\> \<title\> (\<geometry_count\> / \<record_count\> /
\<percent_of_record_count\>%)*\
\<key\> *\<title\> (\<percent_of_record_count\>%)*

The default value of this property is *gmlcGeometryCount*.
