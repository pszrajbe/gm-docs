# GetPointDescription Method

### Description

The **GetPointDescription** method builds a point description string
describing the units and format specification of a particular point
type. It combines the results of other options, such as the
[**HeightDisplayOpt**](CS_HeightDisplayOpt_Property.htm),
[**GeogCoordOrd**](CS_GeogCoordOrd_Property.htm), and properties for
default units, into one description of the specified point type. For
example, the description string for a geographic point string might be
\"Lat, Lon (d:m:s), Hgt (m)\".

### Syntax

object.**GetPointDescription(*PointStringType, DescriptionType,
pDescriptionString*)**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

**PointStringType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Type of point string for which an overall description
string is being returned. Range includes all valid
*CSPointStringConstants* values.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000094.htm) Select to display values for this
argument.

**DescriptionType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Specifies whether to describe a point as it is
accepted as input or as it displays on output. Range includes all valid
*CSDescriptionConstants* values.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000084.htm) Select to display values for this
argument.

**pDescriptionString**

***I/O:*** Output ***R/O:*** Required ***DataType:*** String\
***Description:*** Returned point description string.

### Remarks
