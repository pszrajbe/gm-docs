### MFMeasure Object (Keigan Grid) {#t382255 .heading3}

The MFMeasure object creates a new map by measuring the area of each map
zone of the input map and assigning that value as the data value of the
corresponding cells of the output map.

In order to execute the Measure operation, the
[IgnoreValue](ignorelastpointofpolylines.htm "IgnoreLastPointofPolylines Property (MFDxf - Keigan Grid)"){#h385470
.jumptemplate target="_self"},
[SourceMap](sourcemap_kg_operationlibs_mfmeasureobject_p.htm "SourceMap Property (MFMeasure - Keigan Grid)"){#h385471
.jumptemplate target="_self"},
[StoreOldValue](storeoldvalue_kg_operationlibs_mfmeasureobject_p.htm "StoreOldValue Property (MFMeasure - Keigan Grid)"){#h385472
.jumptemplate target="_self"}, and
[Units](units_kg_operationlibs_mfmeasureobject_p.htm "Units Property (MFMeasure - Keigan Grid)"){#h385473
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35321057 .heading2 fragmentid="900"}

- [[IgnoreValue](ignorelastpointofpolylines.htm "IgnoreLastPointofPolylines Property (MFDxf - Keigan Grid)"){#h385470_2
  .jumptemplate target="_self"}]{#p35321058}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfmeasureobject_p.htm "ProgressIndicator Property (MFMeasure - Keigan Grid)"){#h385474
  .jumptemplate target="_self"}]{#p35321059}
- [[ResultMap](resultmap_kg_operationlibs_mfmeasureobject_p.htm "ResultMap Property (MFMeasure - Keigan Grid)"){#h385475
  .jumptemplate target="_self"}]{#p35321060}
- [[SourceMap](sourcemap_kg_operationlibs_mfmeasureobject_p.htm "SourceMap Property (MFMeasure - Keigan Grid)"){#h385471_2
  .jumptemplate target="_self"}]{#p35321061}
- [[StoreOldValue](storeoldvalue_kg_operationlibs_mfmeasureobject_p.htm "StoreOldValue Property (MFMeasure - Keigan Grid)"){#h385472_2
  .jumptemplate target="_self"}]{#p35321062}
- [[Units](units_kg_operationlibs_mfmeasureobject_p.htm "Units Property (MFMeasure - Keigan Grid)"){#h385473_2
  .jumptemplate target="_self"}]{#p35321063}

The properties of the MFMeasure object provide the following information
and controls:

- [Specify a value for which the area calculation will not be
  performed.]{#p35321065}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35321066}
- [Define the output map.]{#p35321067}
- [Specify the input map.]{#p35321068}
- [The option to store the original zone value as the legend text of the
  corresponding zone of the output map.]{#p35321069}
- [Specify the units used to measure area.]{#p35321070}

## Methods {#p35321071 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfmeasureobject_m.htm "Execute Method (MFMeasure - Keigan Grid)"){#h385476
  .jumptemplate target="_self"}]{#p35321072}

The Execute methods results in a new map being created according to the
properties of the MFMeasure object.

## Remarks {#p35321074 .heading2 fragmentid="146480"}

The Measure operation is used to determine the area of landscape
features such as crops, rock types, soil types, tree cover, catchments,
electoral zones, postal code zones, or land-use areas.

## Sample Form Layout and Code {#p35321076 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFMeasure object.

This form is an example interface for the object

![](385468.gif){#f385468 .embeddedgiffiletemplate height="225"
width="479" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfmeasureobject_m.htm "Execute Method (MFMeasure - Keigan Grid)"){#h385476_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35321081 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35321082 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35321083 .preformatted-small fragmentid="1368464"}
'cboUnits is a combo box populated with measurement units
```

``` {#p35321084 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35321085 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35321086 .preformatted-small fragmentid="1368465"}
Dim opMeasure As MFMeasure   
```

``` {#p35321087 .preformatted-small fragmentid="1368466"}
Set opMeasure = New MFMeasure
```

``` {#p35321088 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35321089 .preformatted-small fragmentid="1368467"}
'Get the name of the source map from the combo box
```

``` {#p35321090 .preformatted-small fragmentid="1368468"}
Set opMeasure.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35321091 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35321092 .preformatted-small fragmentid="1368469"}
'determine if the original zone values should be stored in the 
```

``` {#p35321093 .preformatted-small fragmentid="1368470"}
'legend text field for each zone of the output map.
```

``` {#p35321094 .preformatted-small fragmentid="1368471"}
IIf chkStore.value = 1, opMeasure.StoreOldValue = True, opMeasure.StoreOldValue = False
```

``` {#p35321095 .preformatted-small fragmentid="12742"}
    
```

``` {#p35321096 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35321097 .preformatted-small fragmentid="1368472"}
'Set the units for the Measure operation
```

``` {#p35321098 .preformatted-small fragmentid="1368489"}
Select Case cboUnits  Case "Cells"
```

``` {#p35321099 .preformatted-small fragmentid="1368473"}
        opMeasure.units = MFCells
```

``` {#p35321100 .preformatted-small fragmentid="1368474"}
    Case "SquareCentimeters"
```

``` {#p35321101 .preformatted-small fragmentid="1368475"}
        opMeasure.units = mfSquareCentimeters
```

``` {#p35321102 .preformatted-small fragmentid="1368476"}
    Case "SquareKilometers"
```

``` {#p35321103 .preformatted-small fragmentid="1368477"}
        opMeasure.units = mfSquareKilometers
```

``` {#p35321104 .preformatted-small fragmentid="1368478"}
    Case "SquareMeters"
```

``` {#p35321105 .preformatted-small fragmentid="1368479"}
        opMeasure.units = mfSquareMeters
```

``` {#p35321106 .preformatted-small fragmentid="1368480"}
    Case "Hectares"
```

``` {#p35321107 .preformatted-small fragmentid="1368481"}
        opMeasure.units = mfHectares
```

``` {#p35321108 .preformatted-small fragmentid="1367370"}
    Case Else
```

``` {#p35321109 .preformatted-small fragmentid="1368473"}
        opMeasure.units = MFCells
```

``` {#p35321110 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35321111 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35321112 .preformatted-small fragmentid="1368482"}
'set the ignore value
```

``` {#p35321113 .preformatted-small fragmentid="1368298"}
Dim objCell As MFCell
```

``` {#p35321114 .preformatted-small fragmentid="1368483"}
If IsNumeric(txtIgnore) Then
```

``` {#p35321115 .preformatted-small fragmentid="1367799"}
    Set objCell = New MFCell
```

``` {#p35321116 .preformatted-small fragmentid="1368484"}
    objCell.Fixed = CLng(txtIgnore)
```

``` {#p35321117 .preformatted-small fragmentid="1368485"}
    Set opMeasure.IgnoreValue = objCell
```

``` {#p35321118 .preformatted-small fragmentid="1367804"}
    Set objCell = Nothing
```

``` {#p35321119 .preformatted-small fragmentid="1368486"}
ElseIf UCase$(txtIgnore.Text) = "VOID" Then   
```

``` {#p35321120 .preformatted-small fragmentid="1367799"}
    Set objCell = New MFCell
```

``` {#p35321121 .preformatted-small fragmentid="1368487"}
    objCell.Void
```

``` {#p35321122 .preformatted-small fragmentid="1368485"}
    Set opMeasure.IgnoreValue = objCell
```

``` {#p35321123 .preformatted-small fragmentid="1367804"}
    Set objCell = Nothing
```

``` {#p35321124 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35321125 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35321126 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35321127 .preformatted-small fragmentid="1368488"}
opMeasure.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
