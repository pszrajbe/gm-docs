### MFOrient Object (Keigan Grid) {#t382306 .heading3}

The MFOrient object uses as input a map of surface elevation data and
creates an output map in which the value of each cell is the slope
orientation of the surface at that point. Slope orientation can be
expressed either as degrees or a by a value indicating compass
direction.

In order to execute the Orient operation, the
[Precise](precise.htm "Precise Property (MFOrient - Keigan Grid)"){#h385034
.jumptemplate target="_self"} and
[SourceMap](sourcemap_kg_operationlibs_mforientobject_p.htm "SourceMap Property (MFOrient - Keigan Grid)"){#h385033
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35333522 .heading2 fragmentid="900"}

- [[Precise](precise.htm "Precise Property (MFOrient - Keigan Grid)"){#h385034_2
  .jumptemplate target="_self"}]{#p35333523}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mforientobject_p.htm "ProgressIndicator Property (MFOrient - Keigan Grid)"){#h385568
  .jumptemplate target="_self"}]{#p35333524}
- [[ResultMap](resultmap_kg_operationlibs_mforientobject_p.htm "ResultMap Property (MFOrient - Keigan Grid)"){#h385569
  .jumptemplate target="_self"}]{#p35333525}
- [[SourceMap](sourcemap_kg_operationlibs_mforientobject_p.htm "SourceMap Property (MFOrient - Keigan Grid)"){#h385033_2
  .jumptemplate target="_self"}]{#p35333526}

The properties of the MFOrient object provide the following information
and controls:

- [Specify whether the slope orientation is expressed in degrees or as a
  value indicating compass direction.]{#p35333528}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35333529}
- [Identify the input map.]{#p35333530}
- [Identify the results map.]{#p35333531}

## Methods {#p35333532 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mforientobject_m.htm "Execute Method (MFOrient - Keigan Grid)"){#h385570
  .jumptemplate target="_self"}]{#p35333533}

The Execute method results in a new map created according to the
properties of the MFOrient object.

## Remarks {#p35333535 .heading2 fragmentid="146480"}

The results of the Orient operation can be used to determine exposure to
solar radiation, prevailing wind, or other weather phenomena.

## Sample Form Layout and Code {#p35333537 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFOrient object.

This form is an example interface for the object:

![](385566.gif){#f385566 .embeddedgiffiletemplate height="189"
width="477" vspace="0" hspace="0" align="bottom" border="0"}\

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mforientobject_m.htm "Execute Method (MFOrient - Keigan Grid)"){#h385570_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35333542 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35333543 .preformatted-small fragmentid="1367788"}
'cboSurfaceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35333544 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35333545 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35333546 .preformatted-small fragmentid="1369093"}
Dim opOrient As MFOrient   
```

``` {#p35333547 .preformatted-small fragmentid="1369094"}
Set opOrient = New MFOrient
```

``` {#p35333548 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35333549 .preformatted-small fragmentid="1368467"}
'Get the name of the source map from the combo box
```

``` {#p35333550 .preformatted-small fragmentid="1369095"}
Set opOrient.SourceMap = m_MapLayers.Item(cboSurfaceMap.ListIndex + 1).Map
```

``` {#p35333551 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35333552 .preformatted-small fragmentid="1369096"}
'set the Orient precision
```

``` {#p35333553 .preformatted-small fragmentid="1369097"}
If optDegrees.value = True Then
```

``` {#p35333554 .preformatted-small fragmentid="1369098"}
    opOrient.Precise = True 'If the Degrees option is selected then Precise equals true
```

``` {#p35333555 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35333556 .preformatted-small fragmentid="1369099"}
    opOrient.Precise = False 'if the Cardinal points option is selected then precise equals false
```

``` {#p35333557 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35333558 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35333559 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35333560 .preformatted-small fragmentid="1369100"}
opOrient.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
