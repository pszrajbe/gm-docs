### MFKrige Object (Keigan Grid) {#t382240 .heading3}

The Krige operation uses a stochastic interpolation technique to
estimate a continuous surface from point data. The MFKrige object uses
as input a map of sparse data points. There must be fewer than 1,000
data points in the map, and all non-data points must have value Void.
The output map has estimated data values based on the input map data
values. The estimated data values are based on known data values found
within a defined interpolation window.

In order to execute the Krige operation, the
[KrigeModel](krigemodel.htm "KrigeModel Property (MFKrige - Keigan Grid)"){#h385449
.jumptemplate target="_self"},
[OutputPrecision](outputprecision_kg_operationlibs_mfkrigeobject_p.htm "OutputPrecision Property (MFKrige - Keigan Grid)"){#h385450
.jumptemplate target="_self"},
[Range](range_kg_operationlibs_mfkrigeobject_p.htm "Range Property (MFKrige)"){#h385451
.jumptemplate target="_self"}, and
[SourceMap](sourcemap_kg_operationlibs_mfkrigeobject_p.htm "SourceMap Property (MFKrige - Keigan Grid)"){#h385452
.jumptemplate target="_self"} properties must be defined. The
[MaskMap](maskmap_kg_operationlibs_mfkrigeobject_p.htm "MaskMap Property (MFKrige - Keigan Grid)"){#h385453
.jumptemplate target="_self"} property is optional.

## Properties {#p35320578 .heading2 fragmentid="900"}

- [[KrigeModel](krigemodel.htm "KrigeModel Property (MFKrige - Keigan Grid)"){#h385449_2
  .jumptemplate target="_self"}]{#p35320579}
- [[MaskMap](maskmap_kg_operationlibs_mfkrigeobject_p.htm "MaskMap Property (MFKrige - Keigan Grid)"){#h385453_2
  .jumptemplate target="_self"}]{#p35320580}
- [[OutputPrecision](outputprecision_kg_operationlibs_mfkrigeobject_p.htm "OutputPrecision Property (MFKrige - Keigan Grid)"){#h385450_2
  .jumptemplate target="_self"}]{#p35320581}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfkrigeobject_p.htm "ProgressIndicator Property (MFKrige - Keigan Grid)"){#h385454
  .jumptemplate target="_self"}]{#p35320582}
- [[Range](range_kg_operationlibs_mfkrigeobject_p.htm "Range Property (MFKrige)"){#h385451_2
  .jumptemplate target="_self"}]{#p35320583}
- [[ResultMap](resultmap_kg_operationlibs_mfkrigeobject_p.htm "ResultMap Property (MFKrige - Keigan Grid)"){#h385455
  .jumptemplate target="_self"}]{#p35320584}
- [[SourceMap](sourcemap_kg_operationlibs_mfkrigeobject_p.htm "SourceMap Property (MFKrige - Keigan Grid)"){#h385452_2
  .jumptemplate target="_self"}]{#p35320585}

The properties of the MFKrige object provide the following information
and controls:

- [Specify which of two Kriging methods are used.]{#p35320587}
- [Define which areas of the input map are to be
  interpolated.]{#p35320588}
- [Define the units and precision of the interpolated values and specify
  the computational precision of the interpolation.]{#p35320589}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35320590}
- [Define the output map.]{#p35320591}
- [Define the window or neighborhood for values used in the
  interpolation.]{#p35320592}
- [Specify the input map.]{#p35320593}

## Methods {#p35320594 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfkrigeobject_m.htm "Execute Method (MFKrige - Keigan Grid)"){#h385456
  .jumptemplate target="_self"}]{#p35320595}

The Execute methods results in a new map being created according to the
properties of the MFKrige object.

## Remarks {#p35320597 .heading2 fragmentid="146480"}

The Krige operation can be used to estimate data such as soil types,
population density, or topography, based on a set of discontinuous,
unevenly spaced, data points . For contour data or remote sensing
imagery with data gaps the Interpolate operation should be used.

The Krige operation should be used only when there is a high degree of
confidence in the exactness of the original data.

## Sample Form Layout and Code {#p35320600 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFKrige object.

This form is an example interface for the object:

![](385447.gif){#f385447 .embeddedgiffiletemplate height="219"
width="480" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfkrigeobject_m.htm "Execute Method (MFKrige - Keigan Grid)"){#h385456_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35320605 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35320606 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35320607 .preformatted-small fragmentid="1368291"}
'cboMaskMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35320608 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35320609 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35320610 .preformatted-small fragmentid="1368415"}
Dim opKrige As MFKrige  
```

``` {#p35320611 .preformatted-small fragmentid="1368416"}
Set opKrige = New MFKrige
```

``` {#p35320612 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35320613 .preformatted-small fragmentid="1368417"}
'Get the name of the source map selected from the combo box
```

``` {#p35320614 .preformatted-small fragmentid="1368418"}
Set opKrige.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35320615 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35320616 .preformatted-small fragmentid="1368304"}
'If user selected a mask map then set it
```

``` {#p35320617 .preformatted-small fragmentid="1368419"}
If Not cboMaskMap.Text = "(none)" Then Set opKrige.MaskMap = m_MapLayers.Item(cboMaskMap.ListIndex).Map
```

``` {#p35320618 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35320619 .preformatted-small fragmentid="1368306"}
'Set the output precision by creating a MFDistance object
```

``` {#p35320620 .preformatted-small fragmentid="1368307"}
Dim objDist As MFDistance
```

``` {#p35320621 .preformatted-small fragmentid="1368308"}
If IsNumeric(txtPrecision) Then
```

``` {#p35320622 .preformatted-small fragmentid="1368420"}
    Set opKrige.OutputPrecision = New MFDistance
```

``` {#p35320623 .preformatted-small fragmentid="1368421"}
    opKrige.OutputPrecision.Magnitude = CDbl(txtPrecision.Text)
```

``` {#p35320624 .preformatted-small fragmentid="1368422"}
    Dim units As MFLinearUnits
```

``` {#p35320625 .preformatted-small fragmentid="1368423"}
    units = GetUnits(cboUnits.Text)
```

``` {#p35320626 .preformatted-small fragmentid="1368424"}
    If units = mfNone Then
```

``` {#p35320627 .preformatted-small fragmentid="1368425"}
        opKrige.OutputPrecision.units = opKrige.SourceMap.Cells.Resolution.units
```

``` {#p35320628 .preformatted-small fragmentid="492483"}
    Else
```

``` {#p35320629 .preformatted-small fragmentid="1368426"}
        If units = opKrige.SourceMap.Cells.Resolution.units Then
```

``` {#p35320630 .preformatted-small fragmentid="1368427"}
            opKrige.OutputPrecision.units = units
```

``` {#p35320631 .preformatted-small fragmentid="1049576"}
        Else
```

``` {#p35320632 .preformatted-small fragmentid="1368428"}
            MsgBox "The output precision units must be the same as the Sparse Data map.", 
```

``` {#p35320633 .preformatted-small fragmentid="1368429"}
vbInformation, "Error"
```

``` {#p35320634 .preformatted-small fragmentid="1368430"}
            Exit Sub
```

``` {#p35320635 .preformatted-small fragmentid="425489"}
        End If
```

``` {#p35320636 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35320637 .preformatted-small fragmentid="12742"}
    
```

``` {#p35320638 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35320639 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35320640 .preformatted-small fragmentid="1368431"}
'Set the range value
```

``` {#p35320641 .preformatted-small fragmentid="1368432"}
If IsNumeric(txtRange) Then opKrige.range = CDbl(txtRange)
```

``` {#p35320642 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35320643 .preformatted-small fragmentid="1368314"}
'Set the precision based on the number of decimal places the user enters
```

``` {#p35320644 .preformatted-small fragmentid="1368315"}
'in the maximum distance field
```

``` {#p35320645 .preformatted-small fragmentid="1368316"}
Dim strValue As String
```

``` {#p35320646 .preformatted-small fragmentid="1368317"}
Dim intPlaces As Integer
```

``` {#p35320647 .preformatted-small fragmentid="1368318"}
Dim x As Integer
```

``` {#p35320648 .preformatted-small fragmentid="1368319"}
strValue = txtPrecision.Text
```

``` {#p35320649 .preformatted-small fragmentid="1368320"}
intPlaces = Len(strValue) - InStr(1, strValue, ".")  'The number of decimal places
```

``` {#p35320650 .preformatted-small fragmentid="1368321"}
If intPlaces = 0 Or intPlaces = Len(strValue) Then
```

``` {#p35320651 .preformatted-small fragmentid="1368322"}
    strValue = "1"  'if there are no decimal places set the precision equal to 1
```

``` {#p35320652 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35320653 .preformatted-small fragmentid="1368323"}
    strValue = "0."
```

``` {#p35320654 .preformatted-small fragmentid="1368324"}
    For x = 1 To intPlaces - 1
```

``` {#p35320655 .preformatted-small fragmentid="1368325"}
        strValue = strValue & 0  'Add the approprate number of decimal places to the precision
```

``` {#p35320656 .preformatted-small fragmentid="1368326"}
    Next x
```

``` {#p35320657 .preformatted-small fragmentid="1368327"}
    strValue = strValue & "1"
```

``` {#p35320658 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35320659 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35320660 .preformatted-small fragmentid="1368328"}
'The precision is set equal to the decimal value created
```

``` {#p35320661 .preformatted-small fragmentid="1368433"}
opKrige.Precision = CDbl(strValue) 
```

``` {#p35320662 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35320663 .preformatted-small fragmentid="1368434"}
'Set the Data model
```

``` {#p35320664 .preformatted-small fragmentid="1368435"}
opKrige.KrigeModel = IIf(optSpherical.value = True, mfSpherical, mfExponential)
```

``` {#p35320665 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35320666 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35320667 .preformatted-small fragmentid="1368436"}
opKrige.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
