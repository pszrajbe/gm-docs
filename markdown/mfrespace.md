### MFRespace Object (Keigan Grid) {#t382365 .heading3}

The MFRespace object produces an output map having the same coverage,
origin, and orientation as the input map, but with a different,
specified, cell resolution. When the cell resolution is increased (the
cells of the output map are larger than the cells of the input map) the
new cell values can be computed as either the average of the
corresponding component cells or as the most frequently occurring
(density) value of the corresponding component cells.

![](385654.gif){#f385654 .embeddedgiffiletemplate height="152"
width="350" vspace="0" hspace="0" align="bottom" border="0"}

When the cell resolution is decreased (the cells of the output map are
smaller than the cells of the input map) the new cell values are equal
to the cell values of the corresponding component cells.

![](385655.gif){#f385655 .embeddedgiffiletemplate height="81"
width="235" vspace="0" hspace="0" align="bottom" border="0"}

In order to execute the Respace operation, the
[Average](average.htm "Average Property (MFRespace - Keigan Grid)"){#h385658
.jumptemplate target="_self"},
[Method](method_kg_operationlibs_mfrespaceobject_p.htm "Method Property (MFRespace - Keigan Grid)"){#h385659
.jumptemplate target="_self"},
[SourceMap](sourcemap_kg_operationlibs_mfrespaceobject_p.htm "SourceMap Property (MFRespace - Keigan Grid)"){#h385660
.jumptemplate target="_self"}, and either the
[CellResolution](cellresolution_kg_operationlibs_mfrespaceobject_p.htm "CellResolution Property (MFRespace - Keigan Grid)"){#h385661
.jumptemplate target="_self"} or
[Ratio](ratio.htm "Ratio Property (MFRespace - Keigan Grid)Property (MFRespace)"){#h385662
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35338290 .heading2 fragmentid="900"}

- [[Average](average.htm "Average Property (MFRespace - Keigan Grid)"){#h385658_2
  .jumptemplate target="_self"}]{#p35338291}
- [[CellResolution](cellresolution_kg_operationlibs_mfrespaceobject_p.htm "CellResolution Property (MFRespace - Keigan Grid)"){#h385661_2
  .jumptemplate target="_self"}]{#p35338292}
- [[Method](method_kg_operationlibs_mfrespaceobject_p.htm "Method Property (MFRespace - Keigan Grid)"){#h385659_2
  .jumptemplate target="_self"}]{#p35338293}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfrespaceobject_p.htm "ProgressIndicator Property (MFRespace - Keigan Grid)"){#h385663
  .jumptemplate target="_self"}]{#p35338294}
- [[Ratio](ratio.htm "Ratio Property (MFRespace - Keigan Grid)Property (MFRespace)"){#h385662_2
  .jumptemplate target="_self"}]{#p35338295}
- [[ResultMap](resultmap_kg_operationlibs_mfrespaceobject_p.htm "ResultMap Property (MFRespace - Keigan Grid)"){#h385664
  .jumptemplate target="_self"}]{#p35338296}
- [[SourceMap](sourcemap_kg_operationlibs_mfrespaceobject_p.htm "SourceMap Property (MFRespace - Keigan Grid)"){#h385660_2
  .jumptemplate target="_self"}]{#p35338297}

The properties of the MFRespace object provide the following information
and controls:

- [Specify the method for computing the output map cell data
  values.]{#p35338299}
- [Define the cell resolution of the output map.]{#p35338300}
- [Specify the method for determining the cell resolution of the output
  map.]{#p35338301}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35338302}
- [Define a scaling factor for computing the cell resolution of the
  output map.]{#p35338303}
- [Define the output map.]{#p35338304}
- [Specify the input map.]{#p35338305}

## Methods {#p35338306 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfrespaceobject_m.htm "Execute Method (MFRespace - Keigan Grid)"){#h385665
  .jumptemplate target="_self"}]{#p35338307}

The Execute method results in a new map created according to the
properties of the MFRespace object.

## Remarks {#p35338309 .heading2 fragmentid="146480"}

The Respace operation is often used to produce a map having the data
content of the input map, and a cell resolution that allows it to be
used with other maps in map operations.

## Sample Form Layout and Code {#p35338311 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFRespace object.

This form is an example interface for the object

![](385656.gif){#f385656 .embeddedgiffiletemplate height="290"
width="482" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfrespaceobject_m.htm "Execute Method (MFRespace - Keigan Grid)"){#h385665_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35338316 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35338317 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35338318 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35338319 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35338320 .preformatted-small fragmentid="1369443"}
Dim opRespace As MFRespace
```

``` {#p35338321 .preformatted-small fragmentid="1369444"}
Set opRespace = New MFRespace
```

``` {#p35338322 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35338323 .preformatted-small fragmentid="1367791"}
'set the map property for the operation
```

``` {#p35338324 .preformatted-small fragmentid="1369445"}
Set opRespace.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35338325 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35338326 .preformatted-small fragmentid="1369125"}
'Check to see which option button was selected
```

``` {#p35338327 .preformatted-small fragmentid="1369446"}
If optNewCellSize.value = True Then
```

``` {#p35338328 .preformatted-small fragmentid="1369447"}
    'The new cell size was selected gather the resolution info
```

``` {#p35338329 .preformatted-small fragmentid="1369448"}
    opRespace.Method = mfResolution
```

``` {#p35338330 .preformatted-small fragmentid="12742"}
    
```

``` {#p35338331 .preformatted-small fragmentid="1369449"}
    'Create a MFDistance object to hold the resolution data
```

``` {#p35338332 .preformatted-small fragmentid="1369450"}
    Dim objDist As MFDistance
```

``` {#p35338333 .preformatted-small fragmentid="1368309"}
    Set objDist = New MFDistance
```

``` {#p35338334 .preformatted-small fragmentid="12742"}
    
```

``` {#p35338335 .preformatted-small fragmentid="1369451"}
    'Find out which resolution units were picked
```

``` {#p35338336 .preformatted-small fragmentid="1369452"}
    If cboUnits.Text = "Inches" Then
```

``` {#p35338337 .preformatted-small fragmentid="1369453"}
        objDist.units = mfInches
```

``` {#p35338338 .preformatted-small fragmentid="1369454"}
    ElseIf cboUnits.Text = "Feet" Then
```

``` {#p35338339 .preformatted-small fragmentid="1369455"}
        objDist.units = mfFeet
```

``` {#p35338340 .preformatted-small fragmentid="1369456"}
    ElseIf cboUnits.Text = "Miles" Then
```

``` {#p35338341 .preformatted-small fragmentid="1369457"}
        objDist.units = mfMiles
```

``` {#p35338342 .preformatted-small fragmentid="1369458"}
    ElseIf cboUnits.Text = "Millimeters" Then
```

``` {#p35338343 .preformatted-small fragmentid="1369459"}
        objDist.units = mfMillimeters
```

``` {#p35338344 .preformatted-small fragmentid="1369460"}
    ElseIf cboUnits.Text = "Centimeters" Then
```

``` {#p35338345 .preformatted-small fragmentid="1369461"}
        objDist.units = mfCentimeters
```

``` {#p35338346 .preformatted-small fragmentid="1369462"}
    ElseIf cboUnits.Text = "Meters" Then
```

``` {#p35338347 .preformatted-small fragmentid="1369463"}
        objDist.units = mfMeters
```

``` {#p35338348 .preformatted-small fragmentid="1369464"}
    ElseIf cboUnits.Text = "Kilometers" Then
```

``` {#p35338349 .preformatted-small fragmentid="1369465"}
        objDist.units = mfKilometers
```

``` {#p35338350 .preformatted-small fragmentid="492483"}
    Else
```

``` {#p35338351 .preformatted-small fragmentid="1369466"}
        objDist.units = mfNone
```

``` {#p35338352 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35338353 .preformatted-small fragmentid="12742"}
    
```

``` {#p35338354 .preformatted-small fragmentid="1369467"}
    'Set the cell size for the resolution
```

``` {#p35338355 .preformatted-small fragmentid="1369468"}
    objDist.Magnitude = CDbl(txtCellSize)
```

``` {#p35338356 .preformatted-small fragmentid="12742"}
    
```

``` {#p35338357 .preformatted-small fragmentid="1369469"}
    'Set the Respaces cell resolution property
```

``` {#p35338358 .preformatted-small fragmentid="1369470"}
    Set opRespace.CellResolution = objDist
```

``` {#p35338359 .preformatted-small fragmentid="12742"}
    
```

``` {#p35338360 .preformatted-small fragmentid="1369471"}
    'Clean up
```

``` {#p35338361 .preformatted-small fragmentid="1368313"}
    Set objDist = Nothing
```

``` {#p35338362 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35338363 .preformatted-small fragmentid="1369472"}
    'The Scaling ratio option was selected set the ratio info
```

``` {#p35338364 .preformatted-small fragmentid="1369473"}
    opRespace.Method = mfRatio
```

``` {#p35338365 .preformatted-small fragmentid="1369474"}
    opRespace.Ratio = CDbl(txtScalingRatio)
```

``` {#p35338366 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35338367 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35338368 .preformatted-small fragmentid="1369475"}
'Check which condensing option has been selected
```

``` {#p35338369 .preformatted-small fragmentid="1368124"}
If optAverage.value = True Then
```

``` {#p35338370 .preformatted-small fragmentid="1369476"}
    opRespace.Average = True  'Average
```

``` {#p35338371 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35338372 .preformatted-small fragmentid="1369477"}
    opRespace.Average = False 'Most Occuring
```

``` {#p35338373 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35338374 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35338375 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35338376 .preformatted-small fragmentid="1369478"}
opRespace.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
