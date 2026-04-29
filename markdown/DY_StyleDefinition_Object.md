# StyleDefinition Object

### Description

The **StyleDefinition** object is used to replace multiple style objects
by providing a generic way of representing style information. The
**StyleDefinition** object contains information about how features
should be rendered and about additional substyles. The rendering
information is included in a collection of **StyleProperties**, and the
substyles are included in the **StyleDefinitions** collection. The
implementation of this object supports aggregation, so it can be used in
the context of preventing other objects from having to implement this
interface. The support for aggregation permits addressing the current
set of style objects by creating fairly small wrapper objects which
address the public API but which internally use the **StyleDefinition**
object to accomplish their work. The following objects are supported,
but they are replaced in functionality by this object:

AnyStyle

AreaStyle

BitmapStyle (including handle of bitmap)

HandleStyle

LinearStyle

PatternedAreaStyle (including Symbol object)

PatternedLinearStyle

PointSymbolStyle (including Symbol object)

SymbolFontStyle

TextStyle (including Font object)

The ProgID of this object is \"GeoMedia.StyleDefinition\".
