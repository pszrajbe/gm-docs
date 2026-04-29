### MFDrain Object (Keigan Grid) {#t382013 .heading3}

The MFDrain object uses as input a DEM (Digital Elevation Model) map
and, either a map of precipitation values, or a single value indicating
uniform precipitation over the area of the map. An output map is created
showing drainage paths, with output data values equal to the total
amount of water passing through a cell, both from precipitation and from
drainage from other cells.

The drain operation predicts stream paths, with precipitation being
assumed to flow downhill from cell to cell. The downhill direction from
each cell is defined as the negative elevation change between the cell
and the eight adjacent cells. If two or more of these elevation changes
are equal, then the flow is divided evenly among them. If none of the
adjacent cells are downhill, then flow ceases.

The operation assumes that all precipitation drains as overland flow,
and that none of it is absorbed or evaporated.

In order to execute the Drain operation, the
[PrecipitationIsMap](precipitationismap.htm "PrecipitationIsMap Property (MFDrain - Keigan Grid)"){#h385127
.jumptemplate target="_self"} property, the
[SurfaceMap](surfacemap_kg_operationlibs_mfdrainobject_p.htm "SurfaceMap Property (MFDrain - Keigan Grid)"){#h385128
.jumptemplate target="_self"} property, and either the
[PrecipitationMap](precipitationmap.htm "PrecipitationMap Property (MFDrain - Keigan Grid)"){#h385129
.jumptemplate target="_self"} or the
[PrecipitationValue](precipitationvalue.htm "PrecipitationValue Property (MFDrain - Keigan Grid)"){#h385130
.jumptemplate target="_self"} property must be defined.

## Properties {#p35300538 .heading2 fragmentid="900"}

- [[PrecipitationIsMap](precipitationismap.htm "PrecipitationIsMap Property (MFDrain - Keigan Grid)"){#h385127_2
  .jumptemplate target="_self"}]{#p35300539}
- [[PrecipitationMap](precipitationmap.htm "PrecipitationMap Property (MFDrain - Keigan Grid)"){#h385129_2
  .jumptemplate target="_self"}]{#p35300540}
- [[PrecipitationValue](precipitationvalue.htm "PrecipitationValue Property (MFDrain - Keigan Grid)"){#h385130_2
  .jumptemplate target="_self"}]{#p35300541}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfdrainobject_p.htm "ProgressIndicator Property (MFDrain - Keigan Grid)"){#h385131
  .jumptemplate target="_self"}]{#p35300542}
- [[ResultMap](resultmap_kg_operationlibs_mfdrainobject_p.htm "ResultMap Property (MFDrain - Keigan Grid)"){#h385132
  .jumptemplate target="_self"}]{#p35300543}
- [[SurfaceMap](surfacemap_kg_operationlibs_mfdrainobject_p.htm "SurfaceMap Property (MFDrain - Keigan Grid)"){#h385128_2
  .jumptemplate target="_self"}]{#p35300544}

The properties of the MFDrain object supply the following information
and controls:

- [A flag indicating whether precipitation values are supplied by a map
  or given as a single value.]{#p35300546}
- [Specify a map of precipitation values.]{#p35300547}
- [Specify a precipitation value to be applied uniformly across the
  study area.]{#p35300548}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35300549}
- [Define the output map.]{#p35300550}
- [Specify a map of elevation data.]{#p35300551}

## Methods {#p35300552 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfdrainobject_m.htm "Execute Method (MFDrain - Keigan Grid)"){#h385133
  .jumptemplate target="_self"}]{#p35300553}

The Execute method results in a new map created according to the
properties of the MFDrain object.

## Remarks {#p35300555 .heading2 fragmentid="146480"}

The Drain operation is used to define a drainage network and predict
areas that could be at flood risk.

## Sample Form Layout and Code {#p35300557 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFDrain object.

This form is an example interface for the object:

![](385125.gif){#f385125 .embeddedgiffiletemplate height="177"
width="506" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfdrainobject_m.htm "Execute Method (MFDrain - Keigan Grid)"){#h385133_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35300562 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35300563 .preformatted-small fragmentid="1367788"}
'cboSurfaceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35300564 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35300565 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35300566 .preformatted-small fragmentid="1367789"}
Dim opDrain As MFDrain
```

``` {#p35300567 .preformatted-small fragmentid="1367790"}
Set opDrain = New MFDrain
```

``` {#p35300568 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35300569 .preformatted-small fragmentid="1367791"}
'set the map property for the operation
```

``` {#p35300570 .preformatted-small fragmentid="1367792"}
Set opDrain.SurfaceMap = m_MapLayers.Item(cboSurfaceMap.ListIndex + 1).Map
```

``` {#p35300571 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35300572 .preformatted-small fragmentid="1367793"}
'Set the properties according to user option selection
```

``` {#p35300573 .preformatted-small fragmentid="1367794"}
If optMap.value = True Then
```

``` {#p35300574 .preformatted-small fragmentid="1367795"}
    opDrain.PrecipitationIsMap = True
```

``` {#p35300575 .preformatted-small fragmentid="1367796"}
    Set opDrain.PrecipitationMap = m_MapLayers.Item(cboMap.ListIndex + 1).Map
```

``` {#p35300576 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35300577 .preformatted-small fragmentid="1367797"}
    opDrain.PrecipitationIsMap = False
```

``` {#p35300578 .preformatted-small fragmentid="1367798"}
    Dim objCell As MFCell
```

``` {#p35300579 .preformatted-small fragmentid="1367799"}
    Set objCell = New MFCell
```

``` {#p35300580 .preformatted-small fragmentid="12742"}
    
```

``` {#p35300581 .preformatted-small fragmentid="1367800"}
    If opDrain.SurfaceMap.ValueType = mfFloat Then
```

``` {#p35300582 .preformatted-small fragmentid="1367801"}
        objCell.Float = CDbl(txtValue.Text)
```

``` {#p35300583 .preformatted-small fragmentid="1367802"}
        Set opDrain.PrecipitationValue = objCell
```

``` {#p35300584 .preformatted-small fragmentid="492483"}
    Else
```

``` {#p35300585 .preformatted-small fragmentid="1367803"}
        objCell.Fixed = CLng(txtValue.Text)
```

``` {#p35300586 .preformatted-small fragmentid="1367802"}
        Set opDrain.PrecipitationValue = objCell
```

``` {#p35300587 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35300588 .preformatted-small fragmentid="12742"}
    
```

``` {#p35300589 .preformatted-small fragmentid="1367804"}
    Set objCell = Nothing
```

``` {#p35300590 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35300591 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35300592 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35300593 .preformatted-small fragmentid="1367805"}
opDrain.Execute
```

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
