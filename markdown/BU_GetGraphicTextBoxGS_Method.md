# GetGraphicTextBox Method

### Description

The **GetGraphicTextBox** method returns the display extent of the given
text geometry, given the coordinate system, map scale, and font
description.

### Syntax

object.**GetGraphicTextBox(*\*pGeometry, MapScale, FontName, FontSize,
FontBold, FontItalic, FontUnderline, \*pCoordSystem*)**

### Elements

**object**

Required. The **GeoMathService** object.

**\*pGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch\
***Description***:

**MapScale**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***:

**FontName**

***I/O***: Input ***R/O***: Required ***DataType***: BSTR\
***Description***:

**FontSize**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***:

**FontBold**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***:

**FontItalic**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***:

**FontUnderline**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***:

**\*pCoordSystem**

***I/O***: Input ***R/O***: Required ***DataType***: CoordSystem\
***Description***:

### Return Value

***DataType***: IDispatch\
***Description***:

### Remarks

Category: PGeoMath.GeometryMath

Uses positional tolerance: No

The function converts a TextPointGeometry object to the footprint of the
geometry in the coordinate system of the input geometry. This is a
scalar function. Each GraphicsTextBox is a polygon, and more
specifically a rectangular polygon, which bounds the text based on the
text contents, font information, and map scale. In determining the
GraphicsTextBox of the geometry, the following rules are followed:

**Font**. In the case of plain text, the Font definition is used to
perform footprint calculations. In the case of rich text, the font
information embedded in the rich text string is used to perform
footprint calculations.

**Footprint height**. Calculated based on the highest and lowest
characters in the string, including both ascenders and descenders.

**Footprint width**. Based on the sum of the widths of all of the
characters in the string, including spaces.

**Multiline text**. The width of the footprint is the width of the
longest line.

**Rotated text**. The footprint is rotated so that it continues to
tightly hug the text, rather than being the MBR of the rotated text.

**Text collections (including "curved" text)**. Each geometry in the
collection has its own footprint that is composed into a collection of
footprints (polygons).

In short, no attempt is made to tightly hug each letter and craft a
highly precise footprint that follows the "contours" of the word.
