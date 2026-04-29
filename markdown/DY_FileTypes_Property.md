# FileTypes Property

### Description

The **FileTypes** property returns a string that contains filtering
information based on supported files types.

### Syntax

object.**FileTypes**

### Elements

**object**

Required. The **SymbolFileProperties** object.

### DataType

Read-Only String

### Remarks

The initial set of strings for the symbol renderer file types are:

- **\"MicroStation Cell Files (\*.cel), \*.cel\"** - for the CEL
  renderer\
- **\"GeoMedia Feature Symbol Files (\*.fsm), \*.fsm\"** - for the FSM
  renderer\
- **\"Scalable Vector Graphics (SVG) Files (\*.svg), \*.svg\"** - for
  the SVG renderer\
- **\"AutoCAD Drawing Files (\*.dwg), \*.dwg\"** - for the DWG renderer\
- **\"GeoMedia Layout Symbol Files Files (\*.sym), \*.sym\"** - for the
  SYM renderer

A portion of these values must be retrieved from a resource since they
appear in the GUI. This property does not require any other property to
be set.
