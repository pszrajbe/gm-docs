### MFTrace Object (Keigan Grid) {#t382552 .heading3}

The MFTrace object measures the perimeter of the polygon or polygons
making up each [![](arrowright.gif){#i389242 .expandicon border="0"}map
zone](javascript:toggleBlock('389242') "Map Zone"){#h389242
.expandingblocktemplate target="_self"} of the input map and assigns
those values to the corresponding areas of the output map. The output
map has the same coverage, origin, orientation, and cell resolution as
the input map. The perimeters are measured in the units of the cell
resolution of the input map; these units become the data units of the
output map. The perimeter is defined as the sum of the lengths of the
external sides of all cells making up the boundary of the polygon. The
perimeter of the following polygon, measured in cells is:

::: {#d389242 .expandingblock style="display:none"}
A map zone is the set of all cells in a map having the same data value.
:::

![](385927.gif){#f385927 .embeddedgiffiletemplate height="124"
width="162" vspace="0" hspace="0" align="bottom" border="0"}

The corresponding cells of the output map would have value \"27.\"

In order the execute the Trace operation, the
[IgnoreValue](ignorevalue_kg_operationlibs_mftraceobject_p.htm "IgnoreValue Property (MFTrace - Keigan Grid)"){#h385930
.jumptemplate target="_self"},
[SourceMap](sourcemap_kg_operationlibs_mftraceobject_p.htm "SourceMap Property (MFTrace - Keigan Grid)"){#h385931
.jumptemplate target="_self"}, and
[StoreOldValue](storeoldvalue_kg_operationlibs_mftraceobject_p.htm "StoreOldValue Property (MFTrace - Keigan Grid)"){#h385932
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35534799 .heading2 fragmentid="900"}

- [[IgnoreValue](ignorevalue_kg_operationlibs_mftraceobject_p.htm "IgnoreValue Property (MFTrace - Keigan Grid)"){#h385930_2
  .jumptemplate target="_self"}]{#p35534800}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mftraceobject_p.htm "ProgressIndicator Property (MFTrace - Keigan Grid)"){#h385933
  .jumptemplate target="_self"}]{#p35534801}
- [[ResultMap](resultmap_kg_operationlibs_mftraceobject_p.htm "ResultMap Property (MFTrace - Keigan Grid)"){#h385934
  .jumptemplate target="_self"}]{#p35534802}
- [[SourceMap](sourcemap_kg_operationlibs_mftraceobject_p.htm "SourceMap Property (MFTrace - Keigan Grid)"){#h385931_2
  .jumptemplate target="_self"}]{#p35534803}
- [[StoreOldValue](storeoldvalue_kg_operationlibs_mftraceobject_p.htm "StoreOldValue Property (MFTrace - Keigan Grid)"){#h385932_2
  .jumptemplate target="_self"}]{#p35534804}

The properties of the MFTrace object provide the following information
and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35534806}
- [Specify the value of a map zone for which no perimeter calculation
  will be made.]{#p35534807}
- [Define the output map.]{#p35534808}
- [Specify the input map.]{#p35534809}
- [Create legend text that records the original map zone values for each
  zone of the output map.]{#p35534810}

## Methods {#p35534811 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mftraceobject_m.htm "Execute Method (MFTrace - Keigan Grid)"){#h385935
  .jumptemplate target="_self"}]{#p35534812}

The Execute method results in a new map created according to the
properties of the MFTrace object.

## Remarks {#p35534814 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35534815 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFTrace object.

This form is an example interface for the object:

![](385928.gif){#f385928 .embeddedgiffiletemplate height="186"
width="473" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mftraceobject_m.htm "Execute Method (MFTrace - Keigan Grid)"){#h385935_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35534820 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35534821 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35534822 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35534823 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35534824 .preformatted-small fragmentid="1370731"}
Dim opTrace As MFTrace   
```

``` {#p35534825 .preformatted-small fragmentid="1370732"}
Set opTrace = New MFTrace
```

``` {#p35534826 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35534827 .preformatted-small fragmentid="1368467"}
'Get the name of the source map from the combo box
```

``` {#p35534828 .preformatted-small fragmentid="1370733"}
Set opTrace.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35534829 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35534830 .preformatted-small fragmentid="1370734"}
'determine if the original zone values should be stored as 
```

``` {#p35534831 .preformatted-small fragmentid="1370735"}
'the legend text for each zone of the output map.
```

``` {#p35534832 .preformatted-small fragmentid="1370736"}
IIf chkStore.value = 1, opTrace.StoreOldValue = True, opTrace.StoreOldValue = False
```

``` {#p35534833 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35534834 .preformatted-small fragmentid="1370737"}
'Set the ignore value for the operation
```

``` {#p35534835 .preformatted-small fragmentid="1368298"}
Dim objCell As MFCell
```

``` {#p35534836 .preformatted-small fragmentid="1370738"}
Set objCell = New MFCell
```

``` {#p35534837 .preformatted-small fragmentid="1368483"}
If IsNumeric(txtIgnore) Then
```

``` {#p35534838 .preformatted-small fragmentid="1368484"}
    objCell.Fixed = CLng(txtIgnore)
```

``` {#p35534839 .preformatted-small fragmentid="1370739"}
    Set opTrace.IgnoreValue = objCell
```

``` {#p35534840 .preformatted-small fragmentid="1367804"}
    Set objCell = Nothing
```

``` {#p35534841 .preformatted-small fragmentid="1370740"}
Else 'The cell will ignore Voids if no zone is selected
```

``` {#p35534842 .preformatted-small fragmentid="1368487"}
    objCell.Void
```

``` {#p35534843 .preformatted-small fragmentid="1370739"}
    Set opTrace.IgnoreValue = objCell
```

``` {#p35534844 .preformatted-small fragmentid="1367804"}
    Set objCell = Nothing
```

``` {#p35534845 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35534846 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35534847 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35534848 .preformatted-small fragmentid="1370741"}
opTrace.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
