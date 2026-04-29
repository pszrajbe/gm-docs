### MFRecode Object (Keigan Grid) {#t382352 .heading3}

The MFRecode object creates a new map from an input map by assigning new
map data values to one or more ranges of values. Each range of data
values in the input map is associated with a single value that is
assigned to the corresponding cells of the new map. More than one range
of data values can be associated with a given output map value.

Input and output maps have the same dimensions, map origin, azimuth,
cell resolution, cell units, and data type.

In order to execute the Recode operation, the
[BuildText](buildtext.htm "BuildText Property (MFRecode - Keigan Grid)"){#h385636
.jumptemplate target="_self"},
[CarryOver](carryover.htm "CarryOver Property (MFRecode - Keigan Grid)"){#h385637
.jumptemplate target="_self"},
[MappingPairList](mappingpairlist.htm "MappingPairList Property (MFRecode - Keigan Grid)"){#h385638
.jumptemplate target="_self"}, and
[SourceMap](sourcemap_kg_operationlibs_mfrecodeobject_p.htm "SourceMap Property (MFRecode - Keigan Grid)"){#h385639
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35524680 .heading2 fragmentid="900"}

- [[BuildText](buildtext.htm "BuildText Property (MFRecode - Keigan Grid)"){#h385636_2
  .jumptemplate target="_self"}]{#p35524681}
- [[CarryOver](newvalue.htm "NewValue Property (MFRecode - Keigan Grid)"){#h385640
  .jumptemplate target="_self"}]{#p35524682}
- [[MappingPairList](mappingpairlist.htm "MappingPairList Property (MFRecode - Keigan Grid)"){#h385638_2
  .jumptemplate target="_self"}]{#p35524683}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfrecodeobject_p.htm "ProgressIndicator Property (MFRecode - Keigan Grid)"){#h385641
  .jumptemplate target="_self"}]{#p35524684}
- [[ResultMap](resultmap_kg_operationlibs_mfrecodeobject_p.htm "ResultMap Property (MFRecode - Keigan Grid)"){#h385642
  .jumptemplate target="_self"}]{#p35524685}
- [[SourceMap](sourcemap_kg_operationlibs_mfrecodeobject_p.htm "SourceMap Property (MFRecode - Keigan Grid)"){#h385639_2
  .jumptemplate target="_self"}]{#p35524686}

The properties of the MFRecode object provide the following information
and controls:

- [Set a flag determining whether text will be generated for the results
  map legend window describing the input map value range that
  corresponds to each map zone.]{#p35524688}
- [Set a flag determining whether map values that are not included in
  any of the defined map value ranges will retain their original values
  or be assigned the [![](arrowright.gif){#i388396 .expandicon
  border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
  .expandingblocktemplate target="_self"} value.]{#p35524689}

  ::: {#d388396 .expandingblock style="display:none"}
  Void is a special map data value indicating the absence of data.
  :::
- [Define a collection of map data value ranges for the input map and
  define the output data value associated with an input value range and
  define the collection of value ranges in the input map that will be
  recoded to a new value in the results map.]{#p35524690}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35524691}
- [Identify the results map.]{#p35524692}
- [Identify the input map.]{#p35524693}

## Methods {#p35524694 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfrecodeobject_m.htm "Execute Method (MFRecode - Keigan Grid)"){#h385643
  .jumptemplate target="_self"}]{#p35524695}

The Execute method results in a new map created according to the
properties of the Recode object.

## Remarks {#p35524697 .heading2 fragmentid="146480"}

The Recode operation is one of the the most commonly used raster map
functions. It is used for data preparation, data extraction, and map
layer editing. Its two primary uses are explicit value extraction and
explicit value reassignment.

## Sample Form Layout and Code {#p35524699 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFRecode object.

This form is an example interface for the object:

![](385634.gif){#f385634 .embeddedgiffiletemplate height="288"
width="482" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfrecodeobject_m.htm "Execute Method (MFRecode - Keigan Grid)"){#h385643_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35524704 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35524705 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35524706 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524707 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35524708 .preformatted-small fragmentid="1369389"}
Dim opRecode As MFRecode 
```

``` {#p35524709 .preformatted-small fragmentid="1369390"}
Dim objMP As MFMappingPair
```

``` {#p35524710 .preformatted-small fragmentid="1369391"}
Dim range As MFRange
```

``` {#p35524711 .preformatted-small fragmentid="1369392"}
Set opRecode = New MFRecode
```

``` {#p35524712 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524713 .preformatted-small fragmentid="1369393"}
'Set the source map equal to selected map
```

``` {#p35524714 .preformatted-small fragmentid="1369394"}
Set opRecode.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35524715 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524716 .preformatted-small fragmentid="1369395"}
'Set the Carry over flag
```

``` {#p35524717 .preformatted-small fragmentid="1369396"}
If chkCarry.value = 1 Then
```

``` {#p35524718 .preformatted-small fragmentid="1369397"}
    opRecode.CarryOver = True
```

``` {#p35524719 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35524720 .preformatted-small fragmentid="1369398"}
    opRecode.CarryOver = False
```

``` {#p35524721 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35524722 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524723 .preformatted-small fragmentid="1369399"}
'Set the build text strings flag
```

``` {#p35524724 .preformatted-small fragmentid="1369400"}
If chkBuild.value = 1 Then
```

``` {#p35524725 .preformatted-small fragmentid="1369401"}
    opRecode.BuildText = True
```

``` {#p35524726 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35524727 .preformatted-small fragmentid="1369402"}
    opRecode.BuildText = False
```

``` {#p35524728 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35524729 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524730 .preformatted-small fragmentid="1369403"}
'The MappingPairList Function (see code sample below) will return a mapping pair list
```

``` {#p35524731 .preformatted-small fragmentid="1369404"}
Set opRecode.MappingPairList = MappingPairList  
```

``` {#p35524732 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524733 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35524734 .preformatted-small fragmentid="1369405"}
opRecode.Execute
```

``` {#p35524735 .preformatted-small fragmentid="1"}
```

``` {#p35524736 .preformatted-small fragmentid="1"}
```

``` {#p35524737 .preformatted-small fragmentid="1369406"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524738 .preformatted-small fragmentid="1369407"}
'   Private Sub: MappingPairList()
```

``` {#p35524739 .preformatted-small fragmentid="120030"}
'
```

``` {#p35524740 .preformatted-small fragmentid="1369408"}
'   Private function returns a Mapping Pair List
```

``` {#p35524741 .preformatted-small fragmentid="120030"}
'
```

``` {#p35524742 .preformatted-small fragmentid="1369409"}
'   Build the mapping pair list from the text the user provided
```

``` {#p35524743 .preformatted-small fragmentid="1369410"}
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524744 .preformatted-small fragmentid="1369411"}
Private Function MappingPairList()
```

``` {#p35524745 .preformatted-small fragmentid="12742"}
    
```

``` {#p35524746 .preformatted-small fragmentid="1369412"}
    Dim objMPL As MFMappingPairList
```

``` {#p35524747 .preformatted-small fragmentid="1369413"}
    Dim objMP As MFMappingPair
```

``` {#p35524748 .preformatted-small fragmentid="1369414"}
    Dim objRange As MFRange
```

``` {#p35524749 .preformatted-small fragmentid="1369415"}
    Dim x As Integer
```

``` {#p35524750 .preformatted-small fragmentid="12742"}
    
```

``` {#p35524751 .preformatted-small fragmentid="1369416"}
    Set objMPL = New MFMappingPairList
```

``` {#p35524752 .preformatted-small fragmentid="12742"}
    
```

``` {#p35524753 .preformatted-small fragmentid="1369417"}
    ''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524754 .preformatted-small fragmentid="1369418"}
    'This code assumes that all values including the ranges and assigning values are positive integers
```

``` {#p35524755 .preformatted-small fragmentid="1369419"}
    For x = 1 To lvAssignments.ListItems.count
```

``` {#p35524756 .preformatted-small fragmentid="17158"}
        
```

``` {#p35524757 .preformatted-small fragmentid="1369420"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''   
```

``` {#p35524758 .preformatted-small fragmentid="1369421"}
        'Step 1) create the Cell for the Mapping Pair
```

``` {#p35524759 .preformatted-small fragmentid="1369422"}
        Set objMP = New MFMappingPair
```

``` {#p35524760 .preformatted-small fragmentid="1369423"}
        Set objMP.Cell = New MFCell
```

``` {#p35524761 .preformatted-small fragmentid="17158"}
        
```

``` {#p35524762 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524763 .preformatted-small fragmentid="1369424"}
        'Check if the assigning value is numeric or VOID
```

``` {#p35524764 .preformatted-small fragmentid="1369425"}
        If IsNumeric(lvAssignments.ListItems(x).Text) Then
```

``` {#p35524765 .preformatted-small fragmentid="1369426"}
            objMP.Cell.Fixed = CLng(lvAssignments.ListItems(x).Text)  'set the assigning value to be fixed
```

``` {#p35524766 .preformatted-small fragmentid="1369427"}
        ElseIf (lvAssignments.ListItems(x).Text) = "VOID" Then
```

``` {#p35524767 .preformatted-small fragmentid="1369428"}
            objMP.Cell.Void 'set the cell to void
```

``` {#p35524768 .preformatted-small fragmentid="425489"}
        End If
```

``` {#p35524769 .preformatted-small fragmentid="1001236"}
            
```

``` {#p35524770 .preformatted-small fragmentid="1369429"}
        Set objMP.RangeList = New MFRangeList
```

``` {#p35524771 .preformatted-small fragmentid="1369430"}
        SetRange objRange
```

``` {#p35524772 .preformatted-small fragmentid="17158"}
        
```

``` {#p35524773 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524774 .preformatted-small fragmentid="1369431"}
        'Build the mapping pair
```

``` {#p35524775 .preformatted-small fragmentid="1369432"}
        BuildMappingPair lvAssignments.ListItems(x).ListSubItems(1).Text, objRange, objMP
```

``` {#p35524776 .preformatted-small fragmentid="12742"}
    
```

``` {#p35524777 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524778 .preformatted-small fragmentid="1369433"}
        'Step 3) Add the Mapping Pair to the Mapping Pair List
```

``` {#p35524779 .preformatted-small fragmentid="1369434"}
        objMPL.Add objMP  'Add the mapping pair to the mapping pair list
```

``` {#p35524780 .preformatted-small fragmentid="1369435"}
        Set objMP = Nothing
```

``` {#p35524781 .preformatted-small fragmentid="12742"}
    
```

``` {#p35524782 .preformatted-small fragmentid="1368326"}
    Next x
```

``` {#p35524783 .preformatted-small fragmentid="1369417"}
    ''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524784 .preformatted-small fragmentid="1369436"}
    'Return the mappingpairlist
```

``` {#p35524785 .preformatted-small fragmentid="1369437"}
    Set MappingPairList = objMPL
```

``` {#p35524786 .preformatted-small fragmentid="73216"}
End Function
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
