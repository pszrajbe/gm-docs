##### Equals Method (MFGeometry - Keigan Grid) {#t381209 .heading5}

The Equals method is of type [![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}. It compares two map geometries
and returns a \"False\" value when the geometries are valid and not
equal. It returns a \"True\" value when the two geometries are either
equal, or the geometry cannot be added to an
[MFGeometries](mfgeometries.htm "MFGeometries Object (Keigan Grid)"){#h383685
.jumptemplate target="_self"} collection, either because the geometry
has not been built or because it does not have enough points.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Syntax {#p35200495 .heading2 fragmentid="5002"}

`object.Equals(compareGeom, Err)`{.monospace}

## Elements {#p35200497 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGeometry](mfgeometry.htm "MFGeometry Object (Keigan Grid)"){#h383238
.jumptemplate target="_self"} object.

*compareGeom*

Required. The
[MFGeometry](mfrefpoint.htm "MFRefPoint Object (Keigan Grid)"){#h383708
.jumptemplate target="_self"} object that is being compared.

*Err*

Required. The
[MFGeometryEqualsError](mfgeometryequalerror.htm "MFGeometryEqualError Enumeration (Keigan Grid)"){#h383901
.jumptemplate target="_self"} identifying the status of the map
geometry.

## Remarks {#p35200504 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
