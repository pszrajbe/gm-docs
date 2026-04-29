### Data Export and Advanced Automation

The **Data Export** objects let you export geometry data (and possibly
attribute data) from any GDO-compliant read-write and/or read-only
warehouse connection to the ShapeFile or DGN file formats. They include:

- **ExportToAutoCADService**
- **ExportToDesignFileService**
- **ExportToGeoRSSService**
- **ExportToGMLService**
- **ExportToMapInfoService**
- **ExportToMstnV8Service**
- **ExportToShapeFileService**
- **ExportToOracleObjectService** - GeoMedia Advantage and GeoMedia
  Professional only
- **ExportToSQLServerService** - GeoMedia Advantage and GeoMedia
  Professional only

The **Advanced Automation** objects include the following:

**Note**: The **Advanced Automation** objects are included only in
GeoMedia Professional.

- **AdvancedGeometryMath** - provides a library of functions is used in
  geometry placement, manipulation, and analysis
- **AdvancedGeoMathService** - provides an interface to the Advanced
  GeoMath library that is callable from the .NET CLR
- **AdvancedSnapService** - facilitates the creation of commands with
  intelligent data-capture abilities
- **GMDigitizingTabletInterface** - manages the input from a digitizing
  tablet and passes it to a Map View or to a command in a generic manner
- **GeometryPlacementService** - provides automation to assist in
  interactively placing geometry; simplifies writing interactive
  digitizing commands by encapsulating much of the work involved with
  digitizing geometry
- **UndoRedoService** - logs information about database modifications
  such as deletes, edits, and inserts so that those modifications can be
  "undone"

The following **Advanced Automation** objects, also included only in
GeoMedia Professional, are used only with Advanced Feature Model (AFM)
add-on applications:

- **CustomChangeFeatureClassAdvisor**
- **CustomDeleteFeatureAdvisor**
- **CustomEditGeometryAdvisor**
- **CustomInsertFeatureAdvisor**
- **CustomMergeFeaturesAdvisor**
- **CustomSnapAdvisor**
- **CustomSplitFeatureAdvisor**
- **CustomUpdateSnappedFeatureAdvsr**
- **SnapOptions**
- **SnapResult**
- **UpdateSnappedFeatureOptions**
