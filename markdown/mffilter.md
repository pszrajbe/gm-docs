### MFFilter Object (Keigan Grid) {#t382049 .heading3}

The MFFilter object creates a new map by applying an image processing
filtering algorithm to the data values of an input map. The operation is
intended for use with continuous map data such as remote sensing image
data or DEMs.

In order to execute the Filter operation, the
[FilterType](filtertype.htm "FilterType Property (MFFilter - Keigan Grid)"){#h385173
.jumptemplate target="_self"} and
[SourceMap](sourcemap_kg_operationlibs_mffilterobject_p.htm "SourceMap Property (MFFilter - Keigan Grid)"){#h385174
.jumptemplate target="_self"} properties must be defined. The
[KernelMap](kernelmap.htm "KernelMap Property (MFFilter - Keigan Grid)"){#h385175
.jumptemplate target="_self"} property is defined only if a custom
filtering kernel is desired; otherwise the default kernel will be used.

## Properties {#p35302335 .heading2 fragmentid="900"}

- [[FilterType](filtertype.htm "FilterType Property (MFFilter - Keigan Grid)"){#h385173_2
  .jumptemplate target="_self"}]{#p35302336}
- [[KernelMap](kernelmap.htm "KernelMap Property (MFFilter - Keigan Grid)"){#h385175_2
  .jumptemplate target="_self"}]{#p35302337}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mffilterobject_p.htm "ProgressIndicator Property (MFFilter - Keigan Grid)"){#h385176
  .jumptemplate target="_self"}]{#p35302338}
- [[ResultMap](resultmap_kg_operationlibs_mffilterobject_p.htm "ResultMap Property (MFFilter - Keigan Grid)"){#h385177
  .jumptemplate target="_self"}]{#p35302339}
- [[SourceMap](sourcemap_kg_operationlibs_mffilterobject_p.htm "SourceMap Property (MFFilter - Keigan Grid)"){#h385174_2
  .jumptemplate target="_self"}]{#p35302340}

The properties of the MFFilter object provide the following information
and controls:

- [Specify the filtering algorithm used to create the new
  map.]{#p35302342}
- [Define a custom filtering kernel.]{#p35302343}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35302344}
- [Define the output map.]{#p35302345}
- [Specify the input map.]{#p35302346}

## Methods {#p35302347 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mffilterobject_m.htm "Execute Method (MFFilter - Keigan Grid)"){#h385178
  .jumptemplate target="_self"}]{#p35302348}

The Execute method results in a new map created according to the
properties of the MFFilter object.

## Remarks {#p35302350 .heading2 fragmentid="146480"}

Possible uses of Filter operation include data and image smoothing,
despeckling and noise reduction, edge detection, remote sensing image
enhancement, creation of shaded relief and pseudo-shaded relief maps,
and generating contours from DEMs.

## Sample Form Layout and Code {#p35302352 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFFilter object. The GUI in
the latest MFcontainer has changed from what is shown below. The example
below demonstrates how to generate a kernel map when no kernel layer is
available.

This form is an example interface for the object:

![](385171.gif){#f385171 .embeddedgiffiletemplate height="221"
width="378" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mffilterobject_m.htm "Execute Method (MFFilter - Keigan Grid)"){#h385178_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35302357 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35302358 .preformatted-small fragmentid="1367865"}
'cboMapList is a combo box populated with map names from the m_MapLayers object
```

``` {#p35302359 .preformatted-small fragmentid="1367866"}
'Text1 is an array of 9 combo boxes
```

``` {#p35302360 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35302361 .preformatted-small fragmentid="1367867"}
'setup variables    
```

``` {#p35302362 .preformatted-small fragmentid="1367868"}
Dim MaskMap As MFMap
```

``` {#p35302363 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35302364 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35302365 .preformatted-small fragmentid="1367869"}
Dim FilterOp As MFFilter
```

``` {#p35302366 .preformatted-small fragmentid="1367870"}
Set FilterOp = New MFFilter
```

``` {#p35302367 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35302368 .preformatted-small fragmentid="1367871"}
' set input map
```

``` {#p35302369 .preformatted-small fragmentid="1367872"}
Set FilterOp.SourceMap = m_MapLayers.Item(cboMapList.ListIndex + 1).Map
```

``` {#p35302370 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35302371 .preformatted-small fragmentid="1367873"}
' set filter type
```

``` {#p35302372 .preformatted-small fragmentid="1367874"}
If optLowPass.value Then FilterOp.FilterType = mfLowPass
```

``` {#p35302373 .preformatted-small fragmentid="1367875"}
If optChavez.value Then FilterOp.FilterType = mfChavez
```

``` {#p35302374 .preformatted-small fragmentid="1367876"}
If optLaplacian1.value Then FilterOp.FilterType = mfLaplacian1
```

``` {#p35302375 .preformatted-small fragmentid="1367877"}
If optLaplacian2.value Then FilterOp.FilterType = mfLaplacian2
```

``` {#p35302376 .preformatted-small fragmentid="1367878"}
If optSobel.value Then FilterOp.FilterType = mfSobel
```

``` {#p35302377 .preformatted-small fragmentid="1367879"}
If optHorizontal.value Then FilterOp.FilterType = mfHorizontalDiff
```

``` {#p35302378 .preformatted-small fragmentid="1367880"}
If optVertical.value Then FilterOp.FilterType = mfVerticalDiff
```

``` {#p35302379 .preformatted-small fragmentid="1367881"}
If optDiagonal.value Then FilterOp.FilterType = mfDiagonalDiff
```

``` {#p35302380 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35302381 .preformatted-small fragmentid="1367882"}
' extract filter map (for applicable filter)
```

``` {#p35302382 .preformatted-small fragmentid="1367883"}
If chkKernel.value And _
```

``` {#p35302383 .preformatted-small fragmentid="1367884"}
    (optLowPass.value Or optChavez.value Or _
```

``` {#p35302384 .preformatted-small fragmentid="1367885"}
    optLaplacian1.value Or optLaplacian2.value) Then
```

``` {#p35302385 .preformatted-small fragmentid="1367886"}
    Dim theval As MFCell
```

``` {#p35302386 .preformatted-small fragmentid="1367887"}
    Dim MBounds As MFRectangle
```

``` {#p35302387 .preformatted-small fragmentid="1367888"}
    Dim MaskVals(9) As Long
```

``` {#p35302388 .preformatted-small fragmentid="1367889"}
    Dim r As Integer
```

``` {#p35302389 .preformatted-small fragmentid="1367890"}
    ' extract values from text boxes and stuff into array
```

``` {#p35302390 .preformatted-small fragmentid="12742"}
    
```

``` {#p35302391 .preformatted-small fragmentid="1367891"}
    For r = Text1.LBound To Text1.UBound
```

``` {#p35302392 .preformatted-small fragmentid="1367892"}
        MaskVals(r + 1 - Text1.LBound) = CLng(Text1.Item(r).Text)
```

``` {#p35302393 .preformatted-small fragmentid="1367893"}
    Next r
```

``` {#p35302394 .preformatted-small fragmentid="1367894"}
    ' set size and default value for mask
```

``` {#p35302395 .preformatted-small fragmentid="12742"}
    
```

``` {#p35302396 .preformatted-small fragmentid="1367895"}
    Set theval = New MFCell
```

``` {#p35302397 .preformatted-small fragmentid="1367896"}
    theval.Void
```

``` {#p35302398 .preformatted-small fragmentid="12742"}
    
```

``` {#p35302399 .preformatted-small fragmentid="1367897"}
    Set MBounds = New MFRectangle
```

``` {#p35302400 .preformatted-small fragmentid="1367898"}
    MBounds.Top = 0
```

``` {#p35302401 .preformatted-small fragmentid="1367899"}
    MBounds.Left = 0
```

``` {#p35302402 .preformatted-small fragmentid="1367900"}
    MBounds.Bottom = 3
```

``` {#p35302403 .preformatted-small fragmentid="1367901"}
    MBounds.Right = 3
```

``` {#p35302404 .preformatted-small fragmentid="12742"}
    
```

``` {#p35302405 .preformatted-small fragmentid="1367902"}
    ' create map and stuff values into it
```

``` {#p35302406 .preformatted-small fragmentid="12742"}
    
```

``` {#p35302407 .preformatted-small fragmentid="1367903"}
    Set MaskMap = New MFMap
```

``` {#p35302408 .preformatted-small fragmentid="1367904"}
    MaskMap.Create MBounds, mfFixed, FilterOp.SourceMap.Cells.Resolution, mfNone, theval
```

``` {#p35302409 .preformatted-small fragmentid="1367905"}
    MaskMap.Cells.PutIntegerData MaskVals, MBounds, 0
```

``` {#p35302410 .preformatted-small fragmentid="12742"}
    
```

``` {#p35302411 .preformatted-small fragmentid="1367906"}
    ' set filter op to use mask
```

``` {#p35302412 .preformatted-small fragmentid="12742"}
    
```

``` {#p35302413 .preformatted-small fragmentid="1367907"}
    Set FilterOp.KernelMap = MaskMap
```

``` {#p35302414 .preformatted-small fragmentid="12742"}
    
```

``` {#p35302415 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35302416 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35302417 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35302418 .preformatted-small fragmentid="1367908"}
FilterOp.Execute 
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
