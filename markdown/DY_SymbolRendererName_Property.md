# SymbolRendererName Property

### Description

The **SymbolRendererName** property specifies the alias string for the
symbol renderer object that is used to return a common symbol format for
an unknown symbol source type. The Behavior Type is Constant or Dynamic
(Dynamic is not supported for 3D), the Node Location is Leaf node, the
Animation is Standard, and the default value is an empty string (which
denotes a pre-defined symbol).

### DataType

String

### Remarks

This property allows the renderer for the symbol to delegate the
interpretation of the symbol to the underlying symbol renderer object.
The set of available symbol renderer names is as follows:

- **\"\"** - denotes the pre-defined symbol renderer name.
- **\"CEL\"** - denotes MicroStation cell file symbol renderer name.
- **\"DWG\"** - denotes AutoCad file symbol renderer name.
- **\"FSM\"** - denotes defsymfile generated symbol renderer name.
- **\"SVG\"** - denotes SVG based symbol renderer name.

This property is supported when used for either 2D or 3D styles.
