# SymbolFileProperties Object

### Description

The **SymbolFileProperties** interface is a generic interface used to
retrieve the properties of a symbol file/source. Each symbol renderer
provides this interface as a way to convey information about it.

The first set of information is about the renderer itself, which does
not require a symbol file/source name to be set in order to get this
information. The available renderer properties are the symbol renderer
name, the description of the symbol renderer (used in the GUI), the file
types supported by the symbol renderer, and whether the symbol renderer
supports multiple symbols or represents a single-symbol renderer.

The second set of information is about the contents of a symbol
file/source. The pieces that can be retrieved are the names of the
symbols in the source (if the symbol renderer does not support multiple
symbols, the property is empty), a description of a named symbol, and
the set of parametric properties for a named symbol.

The ProgIDs of the symbol renderers that support the
**SymbolFileProperties** interface are as follows:

  ----- ----------------------------
  CEL   GeoMedia.CELSymbolRenderer
  DWG   GeoMedia.DWGSymbolRenderer
  FSM   GeoMedia.FSMSymbolRenderer
  SVG   GeoMedia.SVGSymbolRenderer
  SYM   GeoMedia.SYMSymbolRenderer
  ----- ----------------------------
