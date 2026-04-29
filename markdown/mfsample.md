### MFSample Object (Keigan Grid) {#t382399 .heading3}

The MFSample object creates an output map with cell values that are a
sampled subset of the input map. In effect, rows and columns are
selected from the input map at regular intervals, specified by the
HorizontalRatio and VerticalRatio properties, and included in the output
map. Sampling can begin at the upper left-hand corner of the map or at a
point specified by the HorizontalOffset and VerticalOffset properties.
The output map has the same cell resolution, orientation, geometry, and
data type as the input map.

In order to execute the Sample operation, the
[HorizontalRatio](horizontalratio.htm "HorizontalRatio Property (MFSample - Keigan Grid)"){#h385706
.jumptemplate target="_self"},
[SourceMap](sourcemap_kg_operationlibs_mfsampleobject_p.htm "SourceMap Property (MFSample - Keigan Grid)"){#h385707
.jumptemplate target="_self"}, and
[VerticalRatio](verticalratio.htm "VerticalRatio Property (MFSample - Keigan Grid)"){#h385708
.jumptemplate target="_self"} properties must be defined. The
[HorizontalOffset](horizontaloffset.htm "HorizontalOffset Property (MFSample - Keigan Grid)"){#h385709
.jumptemplate target="_self"} and
[VerticalOffset](verticaloffset.htm "VerticalOffset Property (MFSample - Keigan Grid)"){#h385710
.jumptemplate target="_self"} properties are optional.

## Properties {#p35346681 .heading2 fragmentid="900"}

- [[HorizontalOffset](horizontaloffset.htm "HorizontalOffset Property (MFSample - Keigan Grid)"){#h385709_2
  .jumptemplate target="_self"}]{#p35346682}
- [[HorizontalRatio](horizontalratio.htm "HorizontalRatio Property (MFSample - Keigan Grid)"){#h385706_2
  .jumptemplate target="_self"}]{#p35346683}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfsampleobject_p.htm "ProgressIndicator Property (MFSample - Keigan Grid)"){#h385711
  .jumptemplate target="_self"}]{#p35346684}
- [[ResultMap](resultmap_kg_operationlibs_mfsampleobject_p.htm "ResultMap Property (MFSample - Keigan Grid)"){#h385712
  .jumptemplate target="_self"}]{#p35346685}
- [[SourceMap](sourcemap_kg_operationlibs_mfsampleobject_p.htm "SourceMap Property (MFSample - Keigan Grid)"){#h385707_2
  .jumptemplate target="_self"}]{#p35346686}
- [[VerticalOffset](verticaloffset.htm "VerticalOffset Property (MFSample - Keigan Grid)"){#h385710_2
  .jumptemplate target="_self"}]{#p35346687}
- [[VerticalRatio](verticalratio.htm "VerticalRatio Property (MFSample - Keigan Grid)"){#h385708_2
  .jumptemplate target="_self"}]{#p35346688}

The properties of the MFSample object provide the following information
and controls:

- [Specify the sampling start point as a horizontal offset.]{#p35346690}
- [Give the column sampling frequency.]{#p35346691}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35346692}
- [Define the output map.]{#p35346693}
- [Specify the input map.]{#p35346694}
- [Specify the sampling start point as a vertical offset.]{#p35346695}
- [Give the row sampling frequency.]{#p35346696}

## Methods {#p35346697 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfsampleobject_m.htm "Execute Method (MFSample - Keigan Grid)"){#h385713
  .jumptemplate target="_self"}]{#p35346698}

The Execute method results in a new map created according to the
properties of the MFSample object.

## Remarks {#p35346700 .heading2 fragmentid="146480"}

The Sample operation is used to create small, trial maps on which to
test models or operations. It can also be used to extract data from
multi-sample-per-pixel data sources, such as pixel interleaved images
and band interleaved images. The operation is best used with continuous
data.

## Sample Form Layout and Code {#p35346702 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFSample object.

This form is an example interface for the object:

![](385704.gif){#f385704 .embeddedgiffiletemplate height="233"
width="463" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfsampleobject_m.htm "Execute Method (MFSample - Keigan Grid)"){#h385713_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35346707 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35346708 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35346709 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35346710 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35346711 .preformatted-small fragmentid="1369842"}
Dim opSample As MFSample   
```

``` {#p35346712 .preformatted-small fragmentid="1369843"}
Set opSample = New MFSample
```

``` {#p35346713 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35346714 .preformatted-small fragmentid="1368295"}
'Get the name of the target map from the combo box
```

``` {#p35346715 .preformatted-small fragmentid="1369844"}
Set opSample.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35346716 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35346717 .preformatted-small fragmentid="1369845"}
'Set the Vertical Ratio Value
```

``` {#p35346718 .preformatted-small fragmentid="1369846"}
If IsNumeric(txtVertBy) Then
```

``` {#p35346719 .preformatted-small fragmentid="1369847"}
    opSample.VerticalRatio = CLng(txtVertBy.Text)
```

``` {#p35346720 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35346721 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35346722 .preformatted-small fragmentid="1369848"}
'Set the Vertical Offset Value
```

``` {#p35346723 .preformatted-small fragmentid="1369849"}
If IsNumeric(txtVertOff) Then
```

``` {#p35346724 .preformatted-small fragmentid="1369850"}
    opSample.VerticalOffset = CLng(txtVertOff.Text)
```

``` {#p35346725 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35346726 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35346727 .preformatted-small fragmentid="1369851"}
'Set the Hoizontal Offset Value
```

``` {#p35346728 .preformatted-small fragmentid="1369852"}
If IsNumeric(txtHorzOff) Then
```

``` {#p35346729 .preformatted-small fragmentid="1369853"}
    opSample.HorizontalOffset = CLng(txtHorzOff.Text)
```

``` {#p35346730 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35346731 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35346732 .preformatted-small fragmentid="1369854"}
'Set the Horizontal Ratio value
```

``` {#p35346733 .preformatted-small fragmentid="1369855"}
If IsNumeric(txtHorzBy) Then
```

``` {#p35346734 .preformatted-small fragmentid="1369856"}
    opSample.HorizontalRatio = CLng(txtHorzBy.Text)
```

``` {#p35346735 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35346736 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35346737 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35346738 .preformatted-small fragmentid="1369857"}
opSample.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
