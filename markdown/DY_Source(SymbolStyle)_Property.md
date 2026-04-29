# Source (SymbolStyle) Property

### Description

The **Source (SymbolStyle)** property specifies the symbol to be drawn.
The value of the **Source** property is a String. The String value is
interpreted and passed to a symbol renderer. The Behavior Type is
Constant or Dynamic, the Node Location is Leaf node, the Animation is
Standard, and the default value is *gmgroSymbolFilledCircle*.

### DataType

String

### Remarks

For file-based symbols, the property is the path to the file, and
possibly an index into the file. For pre-defined symbols, the string is
a numeric value that represents one of the pre-defined types. The
following lists the format of the **Source** property for each symbol
render name that is provided by the GeoMedia desktop products:

- **CEL** - *filename;cellname*
- **DWG** - *filename*
- **FSM** - *filename;symbolname*
- **SVG** - *filename;symbolname*

The pre-defined symbols have an index that represents their value. The
index is a numeric value that is a string. These values are used when
the **SymbolRendererName** property is set to an empty string.

- *gmgroSymbolSquare* = \"1\" - Square
- *gmgroSymbolCircle* = \"2\" - Circle
- *gmgroSymbolTriangleUp* = \"3\" - Triangle pointing up
- *gmgroSymbolTriangleDown* = \"4\" - Triangle pointing down
- *gmgroSymbolFilledSquare* = \"5\" - Filled Square
- *gmgroSymbolFilledCircle* = \"6\" - Filled Circle
- *gmgroSymbolFilledTriangleUp* = \"7\" - Filled Triangle pointing up
- *gmgroSymbolFilledTriangleDown* = \"8\" - Filled Triangle pointing
  down
- *gmgroSymbolCross* = \"9\" - Cross
- *gmgroSymbolX* = \"10\" - X
- *gmgroSymbolSquareCross* = \"11\" - Cross inside Square
- *gmgroSymbolSquareX* = \"12\" - X inside Square
- *gmgroSymbolDiamond* = \"13\" - Diamond
- *gmgroSymbolFilledDiamond* = \"14\" - Filled Diamond
- *gmgroSymbolStar* = \"15\" - Star
- *gmgroSymbolFilledStar* = \"16\" - Filled Star

Additional symbol formats may be supported by custom software.

This property is supported when used for either 2D or 3D styles. SVG
symbols which have dynamic text built into the symbol are not supported
in 3D.
