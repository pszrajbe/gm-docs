### MFGrade Object (Keigan Grid) {#t382129 .heading3}

The MFGrade object creates a map in which the values are rates of
change. It uses as input a map of continuous data, such as elevation or
temperature, and creates an output map in which the value for each cell
is the gradient at that point.

The value for each cell of the output map is based on the gradients
within the 9-cell window centered on the corresponding cell of the input
map. Gradient is expressed as a percentage, and defined as slope times
100. The gradient between two cells is:

![](385278.gif){#f385278 .embeddedgiffiletemplate height="33"
width="263" vspace="0" hspace="0" align="bottom" border="0"}

where distance is measured in cell resolution units. Either the average
or the maximum gradient within the 9-cell window can be specified.

To execute the Grade operation, the
[GradeType](gradetype.htm "GradeType Property (MFGrade - Keigan Grid)"){#h385030
.jumptemplate target="_self"} and [Sour
ceMap](sourcemap_kg_operationlibs_mfgradeobject_p.htm "SourceMap Property (MFGrade - Keigan Grid)"){#h385029
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35307671 .heading2 fragmentid="900"}

- [[GradeType](gradetype.htm "GradeType Property (MFGrade - Keigan Grid)"){#h385030_2
  .jumptemplate target="_self"}]{#p35307672}
- [[OutputDegrees](outputdegrees_property.htm "OutputDegrees Property (MFGrade - Keigan Grid)"){#h385281
  .jumptemplate target="_self"}]{#p35307673}
- [[OutputPrecision](outputprecision_property_kg_operationlibs_mfgradeobject_p.htm "OutputPrecision Property (MFGrade - Keigan Grid)"){#h385282
  .jumptemplate target="_self"}]{#p35307674}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfgradeobject_p.htm "ProgressIndicator Property (MFGrade - Keigan Grid)"){#h385283
  .jumptemplate target="_self"}]{#p35307675}
- [[ResultMap](resultmap_kg_operationlibs_mfgradeobject_p.htm "ResultMap Property (MFGrade - Keigan Grid)"){#h385028
  .jumptemplate target="_self"}]{#p35307676}
- [[SourceMap](sourcemap_kg_operationlibs_mfgradeobject_p.htm "SourceMap Property (MFGrade - Keigan Grid)"){#h385029_2
  .jumptemplate target="_self"}]{#p35307677}

The properties of the MFGrade object supply the following information
and controls:

- [Specify whether the output values are average, maximum, or Horn
  gradient values.]{#p35307679}
- [Specify if the result of the slope calculation in the Execute method
  is converted to degrees.]{#p35307680}
- [Specify the precision of the Grade result.]{#p35307681}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35307682}
- [Define the output map.]{#p35307683}
- [Specify a map with continuous data values, such as elevation or
  precipitation.]{#p35307684}

## Methods {#p35307685 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfgradeobject_m.htm "Execute Method (MFGrade - Keigan Grid)"){#h385284
  .jumptemplate target="_self"}]{#p35307686}

The Execute method results in a new map created according to the
properties of the MFGrade object.

## Remarks {#p35307688 .heading2 fragmentid="146480"}

The Grade operation is used to determine rates of change or to identify
areas where change is occurring. It is frequently used with elevation
data, but can be applied to any map of continuous data, such as
population density, precipitation, surface roughness, wind velocity,
barometric pressure, crop yields, crime rate, or contaminant
concentration.\
Sample Form Layout and Code.

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFGrade object.

This form is an example interface for the object:

![](385279.gif){#f385279 .embeddedgiffiletemplate height="211"
width="460" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfgradeobject_m.htm "Execute Method (MFGrade - Keigan Grid)"){#h385284_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35307694 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35307695 .preformatted-small fragmentid="1367788"}
'cboSurfaceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35307696 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35307697 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35307698 .preformatted-small fragmentid="1368119"}
Dim opGrade As MFGrade
```

``` {#p35307699 .preformatted-small fragmentid="1368120"}
Set opGrade = New MFGrade
```

``` {#p35307700 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35307701 .preformatted-small fragmentid="1368121"}
'Set the source map from the map specified in the combo box
```

``` {#p35307702 .preformatted-small fragmentid="1368122"}
Set opGrade.SourceMap = m_MapLayers.Item(cboSurfaceMap.ListIndex + 1).Map
```

``` {#p35307703 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35307704 .preformatted-small fragmentid="1368123"}
'Set the Grade type property
```

``` {#p35307705 .preformatted-small fragmentid="1368124"}
If optAverage.value = True Then
```

``` {#p35307706 .preformatted-small fragmentid="1366666"}
    opGrade.GradeType = mfAverageSlope
```

``` {#p35307707 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35307708 .preformatted-small fragmentid="1368125"}
    opGrade.GradeType = mfMaximumSlope
```

``` {#p35307709 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35307710 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35307711 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35307712 .preformatted-small fragmentid="1368126"}
opGrade.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
