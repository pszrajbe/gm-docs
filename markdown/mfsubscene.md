### MFSubscene Object (Keigan Grid) {#t382523 .heading3}

The MFSubscene object creates an output map that is a subarea of the
input map. The new map has the same orientation, map geometry, cell
resolution, and data type as the input map. The operation is equivalent
to cropping a map.

In order to execute the Subscene operation, the
[SourceMap](sourcemap_kg_operationlibs_mfsubsceneobject_p.htm "SourceMap Property (MFSubscene - Keigan Grid)"){#h385886
.jumptemplate target="_self"} and
[SubRectangle](subrectangle.htm "SubRectangle Property (MFSubscene - Keigan Grid)"){#h385887
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35364781 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mfsubsceneobject_p.htm "ProgressIndicator Property (MFSubscene - Keigan Grid)"){#h385888
  .jumptemplate target="_self"}]{#p35364782}
- [[ResultMap](resultmap_kg_operationlibs_mfsubsceneobject_p.htm "ResultMap Property (MFSubscene - Keigan Grid)"){#h385889
  .jumptemplate target="_self"}]{#p35364783}
- [[SourceMap](sourcemap_kg_operationlibs_mfsubsceneobject_p.htm "SourceMap Property (MFSubscene - Keigan Grid)"){#h385886_2
  .jumptemplate target="_self"}]{#p35364784}
- [[SubRectangle](subrectangle.htm "SubRectangle Property (MFSubscene - Keigan Grid)"){#h385887_2
  .jumptemplate target="_self"}]{#p35364785}

The properties of the MFSubscene object provide the following
information and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35364787}
- [Define the output map.]{#p35364788}
- [Specify the input map.]{#p35364789}
- [Define the dimensions of the output map as well as its position with
  reference to the coordinate system of the input map.]{#p35364790}

## Methods {#p35364791 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfsubsceneobject_m.htm "Execute Method (MFSubscene - Keigan Grid)"){#h385890
  .jumptemplate target="_self"}]{#p35364792}

The Execute method results in a new map created according to the
properties of the MFSubscene object.

## Remarks {#p35364794 .heading2 fragmentid="146480"}

The Subscene operation is useful for cropping maps after rotation,
mosaicking, or being imported. It can also be used to create a small map
used to test a model or map operation.

## Sample Form Layout and Code {#p35364796 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFSubscene object.

This form is an example interface for the object

![](385884.gif){#f385884 .embeddedgiffiletemplate height="202"
width="477" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfsubsceneobject_m.htm "Execute Method (MFSubscene - Keigan Grid)"){#h385890_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35364801 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35364802 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35364803 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35364804 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35364805 .preformatted-small fragmentid="1370666"}
Dim opSubScene As MFSubScene    
```

``` {#p35364806 .preformatted-small fragmentid="1370667"}
Set opSubScene = New MFSubScene
```

``` {#p35364807 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35364808 .preformatted-small fragmentid="1368467"}
'Get the name of the source map from the combo box
```

``` {#p35364809 .preformatted-small fragmentid="1370668"}
Set opSubScene.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35364810 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35364811 .preformatted-small fragmentid="1370669"}
'Create a MFRectangle object for the SubScene op
```

``` {#p35364812 .preformatted-small fragmentid="1370670"}
Dim objRect As MFRectangle
```

``` {#p35364813 .preformatted-small fragmentid="1370671"}
Set objRect = New MFRectangle 
```

``` {#p35364814 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35364815 .preformatted-small fragmentid="1370672"}
'Top left corner of rectangle
```

``` {#p35364816 .preformatted-small fragmentid="1370673"}
If IsNumeric(txtFirstRow) Then
```

``` {#p35364817 .preformatted-small fragmentid="1370674"}
    objRect.Top = CLng(txtFirstRow)
```

``` {#p35364818 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35364819 .preformatted-small fragmentid="1370675"}
If IsNumeric(txtFirstCol) Then
```

``` {#p35364820 .preformatted-small fragmentid="1370676"}
    objRect.Left = CLng(txtFirstCol)
```

``` {#p35364821 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35364822 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35364823 .preformatted-small fragmentid="1370677"}
'Bottom right corner of rectangle
```

``` {#p35364824 .preformatted-small fragmentid="1370678"}
If IsNumeric(txtToCol) Then
```

``` {#p35364825 .preformatted-small fragmentid="1370679"}
    objRect.Right = CLng(txtToCol)
```

``` {#p35364826 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35364827 .preformatted-small fragmentid="1370680"}
If IsNumeric(txtToRow) Then
```

``` {#p35364828 .preformatted-small fragmentid="1370681"}
    objRect.Bottom = CLng(txtToRow)
```

``` {#p35364829 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35364830 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35364831 .preformatted-small fragmentid="1370682"}
'Set the rectangle object
```

``` {#p35364832 .preformatted-small fragmentid="1370683"}
Set opSubScene.SubRectangle = objRect 
```

``` {#p35364833 .preformatted-small fragmentid="1370684"}
Set objRect = Nothing 'Clean up
```

``` {#p35364834 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35364835 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35364836 .preformatted-small fragmentid="1370685"}
opSubScene.Execute
```

``` {#p35364837 .preformatted-small fragmentid="1"}
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
