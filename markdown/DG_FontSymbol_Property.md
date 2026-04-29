# FontSymbol Property

### Description

The **FontSymbol** property sets the symbol number to use in the
generation of symbol elements. It is used when *PointGeometry* and
*OrientedPointGeometry* features are exported.

The **FontSymbol** value can be specified as either the actual ASCII
character or the numeric ASCII code for the character, which represents
the symbol for the given font.

The difference between the **Font** and the **FontSymbol** properties is
that the first one defines the font type with which the symbol is
placed, and the latter defines the actual symbol which is placed on a
level along with the element.

Valid **FontSymbol** range is 0-255. The default value is 0.

When a **FontSymbol** value is specified, the point or oriented point
feature is exported as a text element (type17) with a text size of
1-character length. The single character in the text is the symbol
number (**FontSymbol** value).

### Syntax

object.**FontSymbol**

### Elements

**object**

Required. The **ExportToDesignFileService** object.

### DataType

Read-Write Variant (VT_UI1 or VT_BSTR)

### Remarks

Valid Variant types are Byte and Integer.
