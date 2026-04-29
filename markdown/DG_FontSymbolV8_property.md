# FontSymbol Property

### Description

The **FontSymbol** property specifies the symbol to use in the
generation of symbol elements. It is used when **PointGeometry** and
**OrientedPointGeometry** features are exported. The default value is 0.

The **FontSymbol** value can be specified as either the actual character
or the numeric code for the character that represents the symbol for the
given font.

The **Font** property defines the font type with which the symbol is
placed, and the **FontSymbol** property defines the actual symbol that
will be placed when a point or an oriented point feature is exported.

The valid **FontSymbol** range is 0-255 if a numeric code is specified.

When this property is specified, the point or oriented point feature is
exported as a text element (type17) with a text size of one character in
length. The single character in the text is the symbol specified (the
**FontSymbol** value). In the case of an oriented point feature, the
orientation is applied to the symbol.

### Syntax

object.**FontSymbol**

### Elements

**object**

Required. The **ExportToMstnV8Service** object.

### DataType

Read-Write Variant (VT_I2 or VT_BSTR)

### Remarks
