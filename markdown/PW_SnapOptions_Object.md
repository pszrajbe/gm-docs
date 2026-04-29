# SnapOptions Object

### Description

**Note:** This object is used only with Advanced Feature Model (AFM)
add-on applications.

This object is populated by an operation of type Snap with the
processing options that determine its behavior. The object is then
passed to the operation\'s controlling object or custom event handler
objects through the **OverrideOptions** event on the
**CustomSnapAdvisor** interface. The controlling object or custom event
handler objects can then change the processing options on this object in
order to alter the operation\'s behavior. Currently, the options
specified by this object are as follows:

- **SnapTolerance** - Sets the distance from the input point from which
  to search for vector snap points.
- **SnapTypes** - Sets the kinds of vector snap points to locate.
- **SnapHeightMode** - Sets the height mode.
- **FixedHeight** - Sets the default fixed height.
- **RasterTolerance** - Sets the distance from the input point from
  which to search for raster snap points.
- **RasterSnapTypes** - Sets the kinds of raster snap points to locate.
- **RasterNoiseTolerance** - Sets a maximum raster size that is ignored
  for a raster snap.
- **GetClosedSymbolSize** - Returns the minimum and maximum closed
  symbol size tolerance.
- **SetClosedSymbolSize** - Sets the minimum and maximum closed symbol
  size tolerance.
- **GetOpenSymbolSize** - Returns the minimum and maximum open symbol
  size tolerance.
- **SetOpenSymbolSize** - Sets the minimum and maximum open symbol size
  tolerance.

An example of how this object is used: When the Snap Operation populates
**SnapOptions** with the GeoMedia Professional settings, when it passes
the object to the controlling custom event handler object through the
**OverrideOptions** event, and when the custom event handler object
changes the options with its own desired values.

### Remarks
