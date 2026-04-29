### MFScan Object (Keigan Grid) {#t382411 .heading3}

The MFScan object creates a new map of local summary statistics based on
the input map data values found within a roving window. The user defines
the size and shape of the window, as well as the statistic to be
computed. The result of the computation becomes the data value of the
output map cell corresponding to the center of the window.

In order to execute the Scan operation, the
[SourceMap](sourcemap_kg_operationlibs_mfscanobject_p.htm "SourceMap Property (MFScan - Keigan Grid)"){#h385724
.jumptemplate target="_self"},
[Statistic](statistic.htm "Statistic Property (MFScan - Keigan Grid)"){#h385725
.jumptemplate target="_self"},
[WindowShape](windowshape.htm "WindowShape Property (MFScan - Keigan Grid)"){#h385726
.jumptemplate target="_self"}, and
[WindowSize](windowsize.htm "WindowSize Property (MFScan - Keigan Grid)"){#h385727
.jumptemplate target="_self"} properties must be defined. The
[BeyondRadius](beyondradius.htm "BeyondRadius Property (MFScan - Keigan Grid)"){#h385728
.jumptemplate target="_self"},
[MaskMap](maskmap_kg_operationlibs_mfscanobject_p.htm "MaskMap Property (MFScan - Keigan Grid)"){#h385729
.jumptemplate target="_self"} and
[Percentile](percentile_kg_operationlibs_mfscanobject_p.htm "Percentile Property (MFScan - Keigan Grid)"){#h385730
.jumptemplate target="_self"} properties are optional.

## Properties {#p35347731 .heading2 fragmentid="900"}

- [[BeyondRadius](beyondradius.htm "BeyondRadius Property (MFScan - Keigan Grid)"){#h385728_2
  .jumptemplate target="_self"}]{#p35347732}
- [[MaskMap](maskmap_kg_operationlibs_mfscanobject_p.htm "MaskMap Property (MFScan - Keigan Grid)"){#h385729_2
  .jumptemplate target="_self"}]{#p35347733}
- [[Percentile](percentile_kg_operationlibs_mfscanobject_p.htm "Percentile Property (MFScan - Keigan Grid)"){#h385730_2
  .jumptemplate target="_self"}]{#p35347734}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfscanobject_p.htm "ProgressIndicator Property (MFScan - Keigan Grid)"){#h385731
  .jumptemplate target="_self"}]{#p35347735}
- [[ResultMap](resultmap_kg_operationlibs_mfscanobject_p.htm "ResultMap Property (MFScan - Keigan Grid)"){#h385732
  .jumptemplate target="_self"}]{#p35347736}
- [[SourceMap](sourcemap_kg_operationlibs_mfscanobject_p.htm "SourceMap Property (MFScan - Keigan Grid)"){#h385724_2
  .jumptemplate target="_self"}]{#p35347737}
- [[Statistic](statistic.htm "Statistic Property (MFScan - Keigan Grid)"){#h385725_2
  .jumptemplate target="_self"}]{#p35347738}
- [[WindowShape](windowshape.htm "WindowShape Property (MFScan - Keigan Grid)"){#h385726_2
  .jumptemplate target="_self"}]{#p35347739}
- [[WindowSize](windowsize.htm "WindowSize Property (MFScan - Keigan Grid)"){#h385727_2
  .jumptemplate target="_self"}]{#p35347740}

The properties of the MFScan object provide the following information
and controls:

- [Define a circular area of the window that does not contribute to the
  summary statistics.]{#p35347742}
- [Define a mask map that specifies which areas of the input map will be
  used to create the output map.]{#p35347743}
- [Identify the input map.]{#p35347744}
- [Identify the results map.]{#p35347745}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35347746}
- [Specify the statistic to be computed.]{#p35347747}
- [Define the window shape.]{#p35347748}
- [Specify the size of the window.]{#p35347749}

## Methods {#p35347750 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfscanobject_m.htm "Execute Method (MFScan - Keigan Grid)"){#h385733
  .jumptemplate target="_self"}]{#p35347751}

The Execute method results in a new map created according to the
properties of the MFScan object.

## Remarks {#p35347753 .heading2 fragmentid="146480"}

The Scan operation is used to determine local statistics (statistics
based upon proximity), smooth data, characterize boundaries, remove data
anomalies, and define transitions.

## Sample Form Layout and Code {#p35347755 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFScan object.

This form is an example interface for the object

![](385722.gif){#f385722 .embeddedgiffiletemplate height="346"
width="494" vspace="0" hspace="0" align="bottom" border="0"}\
\
This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfscanobject_m.htm "Execute Method (MFScan - Keigan Grid)"){#h385733_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35347759 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35347760 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35347761 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347762 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35347763 .preformatted-small fragmentid="1369869"}
Dim opScan As MFScan
```

``` {#p35347764 .preformatted-small fragmentid="1369870"}
Set opScan = New MFScan
```

``` {#p35347765 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347766 .preformatted-small fragmentid="1369871"}
'set the Source map property for the operation
```

``` {#p35347767 .preformatted-small fragmentid="1369872"}
Set opScan.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35347768 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347769 .preformatted-small fragmentid="1369873"}
'Set the Mask Map Property for the operation
```

``` {#p35347770 .preformatted-small fragmentid="1369874"}
If Not cboMaskMap.Text = "(none)" Then
```

``` {#p35347771 .preformatted-small fragmentid="1369875"}
    Set opScan.MaskMap = m_MapLayers.Item(cboMaskMap.ListIndex).Map
```

``` {#p35347772 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35347773 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347774 .preformatted-small fragmentid="1369876"}
'Set the scanning window shape
```

``` {#p35347775 .preformatted-small fragmentid="1369877"}
IIf optRound.value = True, opScan.WindowShape = mfRound, opScan.WindowShape = mfSquare
```

``` {#p35347776 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347777 .preformatted-small fragmentid="1369878"}
'Set the scanning window size
```

``` {#p35347778 .preformatted-small fragmentid="1368307"}
Dim objDist As MFDistance
```

``` {#p35347779 .preformatted-small fragmentid="1369146"}
Set objDist = New MFDistance
```

``` {#p35347780 .preformatted-small fragmentid="12742"}
    
```

``` {#p35347781 .preformatted-small fragmentid="1369879"}
'The size of the window, Radius size if circle, Length of side if square
```

``` {#p35347782 .preformatted-small fragmentid="1369880"}
objDist.Magnitude = CDbl(txtWindow.Text)
```

``` {#p35347783 .preformatted-small fragmentid="1369881"}
'call a subroutine that returns units of measure for the window
```

``` {#p35347784 .preformatted-small fragmentid="1369882"}
objDist.units = GetUnits(cboUnits(0).Text) 
```

``` {#p35347785 .preformatted-small fragmentid="1369883"}
Set opScan.WindowSize = objDist
```

``` {#p35347786 .preformatted-small fragmentid="1369884"}
Set objDist = Nothing 'clean up
```

``` {#p35347787 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347788 .preformatted-small fragmentid="1369885"}
'Set the beyond radius property if the user specified
```

``` {#p35347789 .preformatted-small fragmentid="1369886"}
If Not txtBeyond.Text = "0" Or Not IsNumeric(txtBeyond.Text) Then
```

``` {#p35347790 .preformatted-small fragmentid="1368309"}
    Set objDist = New MFDistance
```

``` {#p35347791 .preformatted-small fragmentid="12742"}
    
```

``` {#p35347792 .preformatted-small fragmentid="1369887"}
    'The size of the window, Radius size if circle, Length of side if square
```

``` {#p35347793 .preformatted-small fragmentid="1369888"}
    objDist.Magnitude = CDbl(txtBeyond.Text) 
```

``` {#p35347794 .preformatted-small fragmentid="1369889"}
    'call a subroutine that returns units of measure for the window
```

``` {#p35347795 .preformatted-small fragmentid="1369890"}
    objDist.units = GetUnits(cboUnits(1).Text) 
```

``` {#p35347796 .preformatted-small fragmentid="1369891"}
    Set opScan.BeyondRadius = objDist
```

``` {#p35347797 .preformatted-small fragmentid="1369892"}
    Set objDist = Nothing 'clean up
```

``` {#p35347798 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35347799 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347800 .preformatted-small fragmentid="1369893"}
'Set the statistical option
```

``` {#p35347801 .preformatted-small fragmentid="1368124"}
If optAverage.value = True Then
```

``` {#p35347802 .preformatted-small fragmentid="1369894"}
    opScan.Statistic = mfScanAverage
```

``` {#p35347803 .preformatted-small fragmentid="1369895"}
ElseIf optDensity.value = True Then
```

``` {#p35347804 .preformatted-small fragmentid="1369896"}
    opScan.Statistic = mfScanDensity
```

``` {#p35347805 .preformatted-small fragmentid="1369897"}
ElseIf optDeviation.value = True Then
```

``` {#p35347806 .preformatted-small fragmentid="1369898"}
    opScan.Statistic = mfScanDeviation
```

``` {#p35347807 .preformatted-small fragmentid="1369899"}
ElseIf optDiversity.value = True Then
```

``` {#p35347808 .preformatted-small fragmentid="1369900"}
    opScan.Statistic = mfScanDiversity
```

``` {#p35347809 .preformatted-small fragmentid="1369901"}
ElseIf optMajority.value = True Then
```

``` {#p35347810 .preformatted-small fragmentid="1369902"}
    opScan.Statistic = mfScanMajority
```

``` {#p35347811 .preformatted-small fragmentid="1369903"}
ElseIf optMaximum.value = True Then
```

``` {#p35347812 .preformatted-small fragmentid="1369904"}
    opScan.Statistic = mfScanMaximum
```

``` {#p35347813 .preformatted-small fragmentid="1369905"}
ElseIf optMedian.value = True Then
```

``` {#p35347814 .preformatted-small fragmentid="1369906"}
    opScan.Statistic = mfScanMedian
```

``` {#p35347815 .preformatted-small fragmentid="1369907"}
ElseIf optMinimum.value = True Then
```

``` {#p35347816 .preformatted-small fragmentid="1369908"}
    opScan.Statistic = mfScanMinimum
```

``` {#p35347817 .preformatted-small fragmentid="1369909"}
ElseIf optMinority.value = True Then
```

``` {#p35347818 .preformatted-small fragmentid="1369910"}
    opScan.Statistic = mfScanMinority
```

``` {#p35347819 .preformatted-small fragmentid="1369911"}
ElseIf optSum.value = True Then
```

``` {#p35347820 .preformatted-small fragmentid="1369912"}
    opScan.Statistic = mfScanSum
```

``` {#p35347821 .preformatted-small fragmentid="1369913"}
ElseIf optProportional.value = True Then
```

``` {#p35347822 .preformatted-small fragmentid="1369914"}
    opScan.Statistic = mfScanProportional
```

``` {#p35347823 .preformatted-small fragmentid="1369915"}
ElseIf optTotal.value = True Then
```

``` {#p35347824 .preformatted-small fragmentid="1369916"}
    opScan.Statistic = mfScanTotal
```

``` {#p35347825 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35347826 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347827 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35347828 .preformatted-small fragmentid="1369917"}
opScan.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
