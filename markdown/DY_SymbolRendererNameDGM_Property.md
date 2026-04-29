# SymbolRendererName Property

### Description

The **SymbolRendererName** property returns the renderer name of the
symbol renderer.

### Syntax

object.**SymbolRendererName**

### Elements

**object**

Required. The **SymbolFileProperties** object.

### DataType

Read-Only String

### Remarks

The set of supported symbol renderer names are:

- **\"CEL\"** - MicroStation cell files\
- **\"FSM\"** - GeoMedia Feature Symbol files generated using DefSymFile
  utility\
- **\"SVG\"** - Scalable Vector Graphics (SVG) files\
- **\"DWG\"** - AutoCAD drawing files\
- **\"SYM\"** - GeoMedia Layout symbol files

This property does not require any other property to be set.
