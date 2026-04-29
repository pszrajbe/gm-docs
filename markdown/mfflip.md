### MFFlip Object (Keigan Grid) {#t382098 .heading3}

The MFFlip object creates a new map that mirrors the input map in the
horizontal, vertical, or both horizontal and vertical, directions. The
map legend parameters of the input map are assigned to the output map.

In order to execute the Flip operation the
[SourceMap](sourcemap_kg_operationlibs_mfflipobject_p.htm "SourceMap Property (MFFlip - Keigan Grid)"){#h385240
.jumptemplate target="_self"} property and either the
[Horizontal](horizontal.htm "Horizontal Property (MFFlip - Keigan Grid)"){#h385241
.jumptemplate target="_self"}, the
[Vertical](vertical.htm "Vertical Property (MFFlip - Keigan Grid)"){#h385242
.jumptemplate target="_self"}, or both the
[Horizontal](horizontal.htm "Horizontal Property (MFFlip - Keigan Grid)"){#h385241_2
.jumptemplate target="_self"} and
[Vertical](vertical.htm "Vertical Property (MFFlip - Keigan Grid)"){#h385242_2
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35304865 .heading2 fragmentid="900"}

- [[Horizontal](horizontal.htm "Horizontal Property (MFFlip - Keigan Grid)"){#h385241_3
  .jumptemplate target="_self"}]{#p35304866}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfflipobject_p.htm "ProgressIndicator Property (MFFlip - Keigan Grid)"){#h385243
  .jumptemplate target="_self"}]{#p35304867}
- [[ResultMap](resultmap_kg_operationlibs_mfflipobject_p.htm "ResultMap Property (MFFlip - Keigan Grid)"){#h385244
  .jumptemplate target="_self"}]{#p35304868}
- [[SourceMap](sourcemap_kg_operationlibs_mfflipobject_p.htm "SourceMap Property (MFFlip - Keigan Grid)"){#h385240_2
  .jumptemplate target="_self"}]{#p35304869}
- [[Vertical](vertical.htm "Vertical Property (MFFlip - Keigan Grid)"){#h385242_3
  .jumptemplate target="_self"}]{#p35304870}

The properties of the MFFlip object provide the following information
and controls:

- [Specify that the output map be created by mirroring across a
  horizontal line.]{#p35304872}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35304873}
- [Define the output map.]{#p35304874}
- [Specify the input map.]{#p35304875}
- [Specify that the output map be created by mirroring across a vertical
  line.]{#p35304876}

## Methods {#p35304877 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfflipobject_m.htm "Execute Method (MFFlip - Keigan Grid)"){#h385245
  .jumptemplate target="_self"}]{#p35304878}

The Execute method results in a new map created according to the
properties of the MFFlip object.

## Remarks {#p35304880 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35304881 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFFlip object.

This form is an example interface for the object:

![](385238.gif){#f385238 .embeddedgiffiletemplate height="262"
width="449" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfflipobject_m.htm "Execute Method (MFFlip - Keigan Grid)"){#h385245_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35304886 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35304887 .preformatted-small fragmentid="1368069"}
'cboInputMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35304888 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35304889 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35304890 .preformatted-small fragmentid="1368070"}
Dim opFlip As MFFlip
```

``` {#p35304891 .preformatted-small fragmentid="1368071"}
Set opFlip = New MFFlip
```

``` {#p35304892 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35304893 .preformatted-small fragmentid="1367791"}
'set the map property for the operation
```

``` {#p35304894 .preformatted-small fragmentid="1368072"}
Set opFlip.SourceMap = m_MapLayers.Item(cboInputMap.ListIndex + 1).Map
```

``` {#p35304895 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35304896 .preformatted-small fragmentid="1368073"}
'Set the Vertical flip property
```

``` {#p35304897 .preformatted-small fragmentid="1368074"}
If chkVert.value = 1 Then
```

``` {#p35304898 .preformatted-small fragmentid="1368075"}
    opFlip.Vertical = True 'Flip Vertically
```

``` {#p35304899 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35304900 .preformatted-small fragmentid="1368076"}
    opFlip.Vertical = False 'Don't flip vertically
```

``` {#p35304901 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35304902 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35304903 .preformatted-small fragmentid="1368077"}
'Set the Horizontal flip property
```

``` {#p35304904 .preformatted-small fragmentid="1368078"}
If chkHorz.value = 1 Then
```

``` {#p35304905 .preformatted-small fragmentid="1368079"}
    opFlip.Horizontal = True  'Flip Horizontally
```

``` {#p35304906 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35304907 .preformatted-small fragmentid="1368080"}
    opFlip.Horizontal = False  'Don't flip Horizontally
```

``` {#p35304908 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35304909 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35304910 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35304911 .preformatted-small fragmentid="1368081"}
opFlip.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
