# TargetEPSGCode Property

[Example](https://sgisupport.intergraph.com/infocenter/index?page=content&id=CE2330)

### Description

The **TargetEPSGCode** property specifies the EPSG code to be used
during the export.

### Syntax

object.**TargetEPSGCode**

### Elements

**object**

Required. The **ExportToFGDBService** object.

### DataType

Read-Write long

### Remarks

If the WKT is understandable by the FGDB API but cannot be created from
the GeoMedia coordinate system object, this property can be used to set
an EPSG code that will be used to create the target coordinate system
for the data being exported.
