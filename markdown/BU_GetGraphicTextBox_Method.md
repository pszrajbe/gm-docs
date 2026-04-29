# GetGraphicTextBox Method

### Description

The **GetGraphicTextBox** method converts a **TextPointGeometry** object
to the footprint of the geometry in the coordinate system of the input
geometry. This is a scalar function. Each GraphicTextBox is a polygon,
and, more specifically, is a rectangular polygon which bounds the text
based on the text contents, font information, and map scale. In
determining the GraphicsTextBox of the geometry, the following rules are
followed:

- **Font**. In the case of plain text, the font definition is used to
  perform the footprint calculations. In the case of rich text, the font
  information embedded in the rich text string is used to perform the
  footprint calculations.
- **Footprint height**. Calculated based on the highest and lowest
  characters in the string, including both ascenders and descenders.
- **Footprint width**. Based on the sum of the widths of all of the
  characters in the string, including spaces.
- **Multiline text**. The width of the footprint is the width of the
  longest line.
- **Rotated text**. The footprint is rotated so that it continues to
  tightly hug the text, rather than being the MBR of the rotated text.
- **Text collections (including \"curved\" text)**. Each geometry in the
  collection has its own footprint composed into the collection of
  footprints (polygons).

To summarize, no attempt is made to tightly hug each letter and to craft
a highly precise footprint that follows the \"contours\" of the word.

### Syntax

object.**GetGraphicTextBox(*InputGeometry, MapScale, FontName, FontSize,
FontBold, FontItalic, FontUnderline, objCoordSystem*)**

### Elements

**object**

Required. The **GeometryMath** object.

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The text geometry or the **GeometryCollection** that
contains text geometries that is used to perform the footprint
calculation.

**MapScale**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description:*** The scale of the map that contins the text labels.
This parameter represents the denominator of the scale; for example, if
the map scale is 1:25,000, this parameter should have the value 25,000.

**FontName**

***I/O***: *Input* **R/O**: **** Optional **DataType**: **** String\
***Description:*** The font name of the text that is used to perform the
footprint calculations. If this parameter is missing, the Arial font is
used. In the case of rich text, embedded font information overrides this
parameter when performing footprint calculations.

**FontSize**

***I/O***: *Input* **R/O**: **** Required **DataType**: **** Double\
***Description:*** The size of the font that is used for the footprint
calculations. In the case of rich text, embedded font information
overrides this parameter when performing footprint calculations.

**FontBold**

***I/O***: *Input* **R/O**: **** Required **DataType**: **** Boolean\
***Description:*** In the case of rich text, embedded font information
overrides this parameter when performing footprint calculations.

**FontItalic**

***I/O***: *Input* **R/O**: **** Required **DataType**: **** Boolean\
***Description:*** In the case of rich text, embedded font information
overrides this parameter when performing footprint calculations.

**FontUnderline**

***I/O***: *Input* **R/O**: **** Required **DataType**: **** Boolean\
***Description:*** In the case of rich text, embedded font information
overrides this parameter when performing footprint calculations.

**objCoordSystem**

***I/O***: *Input* **R/O**: **** Required **DataType**: ****
**CoordSystem**\
***Description:*** The coordinate system of the input geometry.

### Return Value

***DataType:*** Object\
***Description***: The **OutputGeometry** is a **PolygonGeometry** or a
**GeometryCollection** that is composed of **PolygonGeometry** objects.
