### MFInterpolate Object (Keigan Grid) {#t382200 .heading3}

The MFInterpolate object uses as input a map of sparse or discontinuous
data and uses a two-pass interpolation to estimate the unknown data
values. An interpolation grid can be specified for the first pass; on
the second pass, values are interpolated for all cells having value
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}. The operation works best with
semi-continuous data such as contours or remote sensing imagery with
gaps.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

In order to execute the Interpolate operation, the
[FirstPassGridSpacing](firstpassgridspacing_kg_operationlibs_mfinterpolateobject_p.htm "FirstPassGridSpacing Property (MFInterpolate - Keigan Grid)"){#h385388
.jumptemplate target="_self"},
[OutputPrecision](outputprecision_kg_operationlibs_mfinterpolateobject_p.htm "MaskMap Property (MFInterpolate - Keigan Grid)"){#h385389
.jumptemplate target="_self"},,
[SearchRadius](searchradius_kg_operationlibs_mfinterpolateobject_p.htm "SearchRadius Property (MFInterpolate - Keigan Grid)"){#h385390
.jumptemplate target="_self"},
[SourceMap](sourcemap_kg_operationlibs_mfinterpolateobject_p.htm "SourceMap Property (MFInterpolate - Keigan Grid)"){#h385391
.jumptemplate target="_self"}, and
[WeightingMethod](weightingmethod_mfinterpolateobject.htm "WeightingMethod Property (MFInterpolate - Keigan Grid)"){#h385392
.jumptemplate target="_self"} properties must be defined. The
[MaskMap](maskmap_kg_operationlibs_mfinterpolateobject_p.htm "MaskMap Property (MFInterpolate - Keigan Grid)"){#h385393
.jumptemplate target="_self"} property is optional.

## Properties {#p35316037 .heading2 fragmentid="900"}

- [[FirstPassGridSpacing](firstpassgridspacing_kg_operationlibs_mfinterpolateobject_p.htm "FirstPassGridSpacing Property (MFInterpolate - Keigan Grid)"){#h385388_2
  .jumptemplate target="_self"}]{#p35316038}
- [[MaskMap](maskmap_kg_operationlibs_mfinterpolateobject_p.htm "MaskMap Property (MFInterpolate - Keigan Grid)"){#h385393_2
  .jumptemplate target="_self"}]{#p35316039}
- [[OutputPrecision](outputprecision_kg_operationlibs_mfinterpolateobject_p.htm "MaskMap Property (MFInterpolate - Keigan Grid)"){#h385389_2
  .jumptemplate target="_self"}]{#p35316040}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfinterpolateobject_p.htm "ProgressIndicator Property (MFInterpolate - Keigan Grid)"){#h385394
  .jumptemplate target="_self"}]{#p35316041}
- [[ResultMap](resultmap_kg_operationlibs_mfinterpolateobject_p.htm "ResultMap Property (MFInterpolate - Keigan Grid)"){#h385395
  .jumptemplate target="_self"}]{#p35316042}
- [[SearchRadius](searchradius_kg_operationlibs_mfinterpolateobject_p.htm "SearchRadius Property (MFInterpolate - Keigan Grid)"){#h385390_2
  .jumptemplate target="_self"}]{#p35316043}
- [[SourceMap](sourcemap_kg_operationlibs_mfinterpolateobject_p.htm "SourceMap Property (MFInterpolate - Keigan Grid)"){#h385391_2
  .jumptemplate target="_self"}]{#p35316044}
- [[WeightingMethod](weightingmethod_mfinterpolateobject.htm "WeightingMethod Property (MFInterpolate - Keigan Grid)"){#h385392_2
  .jumptemplate target="_self"}]{#p35316045}

The properties of the MFInterpolate object provide the following
information and controls:

- [Specify the coarseness of the first pass of the
  interpolation.]{#p35316047}
- [Define which areas of the input map are to be
  interpolated.]{#p35316048}
- [Define the precision of the interpolated values.]{#p35316049}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35316050}
- [Define the output map.]{#p35316051}
- [Define the window or neighborhood for values used in the
  interpolation.]{#p35316052}
- [Specify the input map.]{#p35316053}
- [Specify which of two interpolation weighting methods are
  used.]{#p35316054}

## Methods {#p35316055 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfinterpolateobject_m.htm "Execute Method (MFInterpolate - Keigan Grid)"){#h385396
  .jumptemplate target="_self"}]{#p35316056}

The Execute methods results in a new map being created according to the
properties of the MFInterpolate object.

## Remarks {#p35316058 .heading2 fragmentid="146480"}

### Sample Form Layout and Code {#p35316059 .heading3 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFInterpolate object.

This form is an example interface for the object:

![](385386.gif){#f385386 .embeddedgiffiletemplate height="264"
width="492" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfinterpolateobject_m.htm "Execute Method (MFInterpolate - Keigan Grid)"){#h385396_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35316064 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35316065 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35316066 .preformatted-small fragmentid="1368291"}
'cboMaskMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35316067 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316068 .preformatted-small fragmentid="1368292"}
'The Interpolate operation object
```

``` {#p35316069 .preformatted-small fragmentid="1368293"}
Dim opInterpolate As MFInterpolate  
```

``` {#p35316070 .preformatted-small fragmentid="1368294"}
Set opInterpolate = New MFInterpolate
```

``` {#p35316071 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316072 .preformatted-small fragmentid="1368295"}
'Get the name of the target map from the combo box
```

``` {#p35316073 .preformatted-small fragmentid="1368296"}
Set opInterpolate.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35316074 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316075 .preformatted-small fragmentid="1368297"}
'Set the first pass grid spacing
```

``` {#p35316076 .preformatted-small fragmentid="1368298"}
Dim objCell As MFCell
```

``` {#p35316077 .preformatted-small fragmentid="1368299"}
If IsNumeric(txtFirstPass) Then
```

``` {#p35316078 .preformatted-small fragmentid="1367799"}
    Set objCell = New MFCell
```

``` {#p35316079 .preformatted-small fragmentid="1368300"}
    objCell.Fixed = Val(txtFirstPass) 'MFCell holds the First pass grid spacing value
```

``` {#p35316080 .preformatted-small fragmentid="1368301"}
    'objCell.ValueType = mfFixed
```

``` {#p35316081 .preformatted-small fragmentid="1368302"}
    Set opInterpolate.FirstPassGridSpacing = objCell
```

``` {#p35316082 .preformatted-small fragmentid="1368303"}
    Set objCell = Nothing ' Clean up
```

``` {#p35316083 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35316084 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316085 .preformatted-small fragmentid="1368304"}
'If user selected a mask map then set it
```

``` {#p35316086 .preformatted-small fragmentid="1368305"}
If Not cboMaskMap.Text = "(none)" Then Set opInterpolate.MaskMap = m_MapLayers.Item(cboMaskMap.ListIndex).Map
```

``` {#p35316087 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316088 .preformatted-small fragmentid="1368306"}
'Set the output precision by creating a MFDistance object
```

``` {#p35316089 .preformatted-small fragmentid="1368307"}
Dim objDist As MFDistance
```

``` {#p35316090 .preformatted-small fragmentid="1368308"}
If IsNumeric(txtPrecision) Then
```

``` {#p35316091 .preformatted-small fragmentid="1368309"}
    Set objDist = New MFDistance
```

``` {#p35316092 .preformatted-small fragmentid="1368310"}
    objDist.Magnitude = CDbl(txtPrecision.Text) 'Magnitude of the precision
```

``` {#p35316093 .preformatted-small fragmentid="1368311"}
    objDist.units = GetUnits(cboUnits(0).Text) 'Units for the precision
```

``` {#p35316094 .preformatted-small fragmentid="1368312"}
    Set opInterpolate.OutputPrecision = objDist
```

``` {#p35316095 .preformatted-small fragmentid="1368313"}
    Set objDist = Nothing
```

``` {#p35316096 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35316097 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316098 .preformatted-small fragmentid="1368314"}
'Set the precision based on the number of decimal places the user enters
```

``` {#p35316099 .preformatted-small fragmentid="1368315"}
'in the maximum distance field
```

``` {#p35316100 .preformatted-small fragmentid="1368316"}
Dim strValue As String
```

``` {#p35316101 .preformatted-small fragmentid="1368317"}
Dim intPlaces As Integer
```

``` {#p35316102 .preformatted-small fragmentid="1368318"}
Dim x As Integer
```

``` {#p35316103 .preformatted-small fragmentid="1368319"}
strValue = txtPrecision.Text
```

``` {#p35316104 .preformatted-small fragmentid="1368320"}
intPlaces = Len(strValue) - InStr(1, strValue, ".")  'The number of decimal places
```

``` {#p35316105 .preformatted-small fragmentid="1368321"}
If intPlaces = 0 Or intPlaces = Len(strValue) Then
```

``` {#p35316106 .preformatted-small fragmentid="1368322"}
    strValue = "1"  'if there are no decimal places set the precision equal to 1
```

``` {#p35316107 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35316108 .preformatted-small fragmentid="1368323"}
    strValue = "0."
```

``` {#p35316109 .preformatted-small fragmentid="1368324"}
    For x = 1 To intPlaces - 1
```

``` {#p35316110 .preformatted-small fragmentid="1368325"}
        strValue = strValue & 0  'Add the approprate number of decimal places to the precision
```

``` {#p35316111 .preformatted-small fragmentid="1368326"}
    Next x
```

``` {#p35316112 .preformatted-small fragmentid="1368327"}
    strValue = strValue & "1"
```

``` {#p35316113 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35316114 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316115 .preformatted-small fragmentid="1368328"}
'The precision is set equal to the decimal value created
```

``` {#p35316116 .preformatted-small fragmentid="1368329"}
opInterpolate.OutputPrecision = Val(strValue)  
```

``` {#p35316117 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316118 .preformatted-small fragmentid="1368330"}
'Set the Search Radius Property
```

``` {#p35316119 .preformatted-small fragmentid="1368331"}
If IsNumeric(txtRadius) Then
```

``` {#p35316120 .preformatted-small fragmentid="1368309"}
    Set objDist = New MFDistance
```

``` {#p35316121 .preformatted-small fragmentid="1368332"}
    objDist.Magnitude = CDbl(txtRadius) 'Magnitude of the precision
```

``` {#p35316122 .preformatted-small fragmentid="1368333"}
    objDist.units = GetUnits(cboUnits(1).Text) 'Units for the precision
```

``` {#p35316123 .preformatted-small fragmentid="1368334"}
    Set opInterpolate.SearchRadius = objDist
```

``` {#p35316124 .preformatted-small fragmentid="1368313"}
    Set objDist = Nothing
```

``` {#p35316125 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35316126 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316127 .preformatted-small fragmentid="1368335"}
'Set the weighting method
```

``` {#p35316128 .preformatted-small fragmentid="1368336"}
IIf optInverse.value = True, opInterpolate.WeightingMethod = mfInverse, opInterpolate.WeightingMethod = mfInverseSquare
```

``` {#p35316129 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35316130 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35316131 .preformatted-small fragmentid="1368337"}
opInterpolate.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
