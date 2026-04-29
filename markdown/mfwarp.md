### MFWarp Object (Keigan Grid) {#t382562 .heading3}

The MFWarp object produces an output map which has the data content of
the input map redistributed to the coordinates and map geometry of the
reference map. The input map can be stretched, compressed, rotated, or
otherwise reshaped during this process. Data values are redistributed
according to one of three possible methods.

In order to execute the Warp operation, the
[InputGeometry](inputgeometry_kg_translatorlibs_mfwarpobject_p.htm "InputGeometry Property (MFWarp - Keigan Grid)"){#h385944
.jumptemplate target="_self"},
[SourceMap](sourcemap_kg_translatorlibs_mfwarpobject_p.htm "SourceMap Property (MFWarp - Keigan Grid)"){#h385945
.jumptemplate target="_self"},
[ReferenceGeometry](referncegeometry.htm "ReferenceGeometry Property (MFWarp - Keigan Grid)"){#h385946
.jumptemplate target="_self"},
[ReferenceMap](referncemap.htm "ReferenceMap Property (MFWarp - Keigan Grid)"){#h385947
.jumptemplate target="_self"}, and
[Sampling](sampling_kg_translatorlibs_mfwarpobject_p.htm "Sampling Property (MFWarp - Keigan Grid)"){#h385948
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35369211 .heading2 fragmentid="900"}

- [[InputGeometry](inputgeometry_kg_translatorlibs_mfwarpobject_p.htm "InputGeometry Property (MFWarp - Keigan Grid)"){#h385944_2
  .jumptemplate target="_self"}]{#p35369212}
- [[SourceMap](sourcemap_kg_translatorlibs_mfwarpobject_p.htm "SourceMap Property (MFWarp - Keigan Grid)"){#h385945_2
  .jumptemplate target="_self"}]{#p35369213}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfwarpobject_p.htm "ProgressIndicator Property (MFWarp - Keigan Grid)"){#h385949
  .jumptemplate target="_self"}]{#p35369214}
- [[ReferenceGeometry](referncegeometry.htm "ReferenceGeometry Property (MFWarp - Keigan Grid)"){#h385946_2
  .jumptemplate target="_self"}]{#p35369215}
- [[ReferenceMap](referncemap.htm "ReferenceMap Property (MFWarp - Keigan Grid)"){#h385947_2
  .jumptemplate target="_self"}]{#p35369216}
- [[ResultMap](resultmap_kg_translatorlibs_mfwarpobject_p.htm "ResultMap Property (MFWarp - Keigan Grid)"){#h385950
  .jumptemplate target="_self"}]{#p35369217}
- [[Sampling](sampling_gg_operationlibs_mfwarp2object_p.htm "Sampling Property (MFWarp2 - Keigan Grid)"){#h385951
  .jumptemplate target="_self"}]{#p35369218}

The properties of the MFWarp object provide the following information
and controls:

- [Specify the map geometry associated with the input map that will be
  used by the Warp operation.]{#p35369220}
- [Identify the input map.]{#p35369221}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35369222}
- [Specify the map geometry associated with the reference map that will
  be used by the Warp operation.]{#p35369223}
- [Identify a reference map that supplies the coordinate system and map
  geometry that will be used by the Warp operation]{#p35369224}
- [Identify the output map.]{#p35369225}
- [Specify the method of redistributing data values within the new,
  Warped coordinate system.]{#p35369226}

## Methods {#p35369227 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_translatorlibs_mfwarpobject_m.htm "Execute Method (MFWarp - Keigan Grid)"){#h385952
  .jumptemplate target="_self"}]{#p35369228}

The Execute method results in a new map created according to the
properties of the MFWarp object.

## Remarks {#p35369230 .heading2 fragmentid="146480"}

The Warp operation is used to remove distortion from air photos and
remote sensing imagery, change the projection of a map to match that of
another, and to correct for rotation, scaling, translation, and
projection distortions.

The following map and image formats include map geometries:

- [Shape Files (ARCView)]{#p35369233}
- [DXF (CAD files)]{#p35369234}
- [MidMif (MapInfo)]{#p35369235}
- [FC1/DGN (MicroStation)]{#p35369236}
- [DEM (Digital Elevation Model)]{#p35369237}
- [SDTS (USGS)]{#p35369238}
- [GeoTiff]{#p35369239}
- [ArcInfo ungenerate files]{#p35369240}
- [BNA (AtlasMap)]{#p35369241}
- [MFWorks metafiles]{#p35369242}

## Sample Form Layout and Code {#p35369243 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFWarp object.

This form is an example interface for the object:

![WarpMap](390393.gif){#f390393 .embeddedgiffiletemplate height="263"
width="490" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_translatorlibs_mfwarpobject_m.htm "Execute Method (MFWarp - Keigan Grid)"){#h385952_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35369248 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35369249 .preformatted-small fragmentid="1370782"}
'cboInput is a combo box populated with map names from the m_MapLayers object
```

``` {#p35369250 .preformatted-small fragmentid="1370783"}
'cboReference is a combo box populated with map names from the m_MapLayers object
```

``` {#p35369251 .preformatted-small fragmentid="1370784"}
'cboInputGeo is a combo box populated with geometry names for the cboInput map
```

``` {#p35369252 .preformatted-small fragmentid="1370785"}
'cobReferenceGeo is a combo box populated with map geometry names for the cboReference map
```

``` {#p35369253 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35369254 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35369255 .preformatted-small fragmentid="1370786"}
Dim opWarp As MFWarp
```

``` {#p35369256 .preformatted-small fragmentid="1370787"}
Set opWarp = New MFWarp
```

``` {#p35369257 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35369258 .preformatted-small fragmentid="1370788"}
'Check to make sure we have gemeotries for the input and reference map
```

``` {#p35369259 .preformatted-small fragmentid="1370789"}
If cboReferenceGeo.ListCount = 0 Or cboInputGeo.ListCount = 0 Then
```

``` {#p35369260 .preformatted-small fragmentid="1370790"}
    MsgBox "The input map and the output map must contain geometries in order to perform a warp operation", vbExclamation, "Missing Geometries"
```

``` {#p35369261 .preformatted-small fragmentid="1370791"}
    Set opWarp = Nothing
```

``` {#p35369262 .preformatted-small fragmentid="425516"}
    Exit Sub
```

``` {#p35369263 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35369264 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35369265 .preformatted-small fragmentid="1370792"}
'set the Input map property for the operation
```

``` {#p35369266 .preformatted-small fragmentid="1370793"}
Set opWarp.SourceMap = m_MapLayers.Item(cboInput.ListIndex + 1).Map
```

``` {#p35369267 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35369268 .preformatted-small fragmentid="1370794"}
'Set the Reference map property for the operation
```

``` {#p35369269 .preformatted-small fragmentid="1370795"}
Set opWarp.ReferenceMap = m_MapLayers.Item(cboReference.ListIndex + 1).Map
```

``` {#p35369270 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35369271 .preformatted-small fragmentid="1370796"}
'Set the Input Geometry property for the operation
```

``` {#p35369272 .preformatted-small fragmentid="1370797"}
Set opWarp.InputGeometry = m_MapLayers.Item(cboInput.ListIndex + 1).Map.Geometries.Item(cboInputGeo.ListIndex)
```

``` {#p35369273 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35369274 .preformatted-small fragmentid="1370798"}
'Set the Reference Geometry property for the operation
```

``` {#p35369275 .preformatted-small fragmentid="1370799"}
Set opWarp.ReferenceGeometry = m_MapLayers.Item(cboReference.ListIndex + 1).Map.Geometries.Item(cboReferenceGeo.ListIndex)
```

``` {#p35369276 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35369277 .preformatted-small fragmentid="1370800"}
'Set the sampling technique for the operation
```

``` {#p35369278 .preformatted-small fragmentid="1370801"}
If optBilinear.value = True Then
```

``` {#p35369279 .preformatted-small fragmentid="1370802"}
    opWarp.Sampling = mfBilinear
```

``` {#p35369280 .preformatted-small fragmentid="1370803"}
ElseIf optCubic.value = True Then
```

``` {#p35369281 .preformatted-small fragmentid="1370804"}
    opWarp.Sampling = mfCubic
```

``` {#p35369282 .preformatted-small fragmentid="1370805"}
ElseIf optNearest.value = True Then
```

``` {#p35369283 .preformatted-small fragmentid="1370806"}
    opWarp.Sampling = mfNearest
```

``` {#p35369284 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35369285 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35369286 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35369287 .preformatted-small fragmentid="1370807"}
opWarp.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
