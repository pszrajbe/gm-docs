# SymbolRendererDescription Property

### Description

The **SymbolRendererDescription** property returns a more descriptive
name to be used in the GUI for a symbol renderer.

### Syntax

object.**SymbolRendererDescription**

### Elements

**object**

Required. The **SymbolFileProperties** object.

### DataType

Read-Only String

### Remarks

The initial set of strings for these symbol renderers are:

- **\"MicroStation Cell Files\"** - for the CEL renderer\
- **\"GeoMedia Feature Symbol Files\"** - for the FSM renderer\
- **\"Scalable Vector Graphics (SVG) Files\"** - for the SVG renderer\
- **\"AutoCAD Drawing Files\"** - for the DWG renderer\
- **\"GeoMedia Layout Symbol Files\"** - for the SYM renderer

These values must be retrieved from a resource since they appear in a
GUI. This property does not require any other property to be set.
