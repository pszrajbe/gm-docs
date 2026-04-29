### MFMerge Object (Keigan Grid) {#t382266 .heading3}

The MFMerge object is designed to create a color composite image from
remotely sensed images such as those produced by the Landsat Thematic
Mapper and SPOT satellites. The data values of each input map represent
light intensity within a given band of wavelengths; minimum intensity
has value 0 and maximum intensity has value 255. Up to three input maps
can be specified, each one being explicitly assigned to a color channel:
Red, Green, or Blue.

Input maps should have the same coverage, cell resolution, origin, and
orientation, and have data values ranging from 0 to 255.

In order to execute the Merge operation, the
[BitsPerChannel](bitsperchannel.htm "BitsPerChannel Property (MFMerge - Keigan Grid)"){#h385486
.jumptemplate target="_self"} and at least one of the RedMap, GreenMap,
or BlueMap properties and the relevant \"Weight\" (RedWeight,
GreenWeight, or BlueWeight) properties must be defined. The RedOffset,
GreenOffset, and BlueOffset properties are optional.

## Properties {#p35322027 .heading2 fragmentid="900"}

- [[BitsPerChannel](bitsperchannel.htm "BitsPerChannel Property (MFMerge - Keigan Grid)"){#h385486_2
  .jumptemplate target="_self"}]{#p35322028}
- [[BlueOffset](blueoffset.htm "BlueOffset Property (MFMerge - Keigan Grid)"){#h385487
  .jumptemplate target="_self"}]{#p35322029}
- [[BlueSourceMap](bluesourcemap.htm "BlueSourceMap Property (MFMerge - Keigan Grid)"){#h385488
  .jumptemplate target="_self"}]{#p35322030}
- [[BlueWeight](blueweight.htm "BlueWeight Property (MFMerge - Keigan Grid)"){#h385489
  .jumptemplate target="_self"}]{#p35322031}
- [[GreenOffset](greenoffset.htm "GreenOffset Property (MFMerge - Keigan Grid)"){#h385490
  .jumptemplate target="_self"}]{#p35322032}
- [[GreenSourceMap](greensourcemap.htm "GreenSourceMap Property (MFMerge - Keigan Grid)"){#h385491
  .jumptemplate target="_self"}]{#p35322033}
- [[GreenWeight](greenweight.htm "GreenWeight Property (MFMerge - Keigan Grid)"){#h385492
  .jumptemplate target="_self"}]{#p35322034}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfmergeobject_p.htm "ProgressIndicator Property (MFMerge - Keigan Grid)"){#h385493
  .jumptemplate target="_self"}]{#p35322035}
- [[RedOffset](redoffset.htm "RedOffset Property (MFMerge - Keigan Grid)"){#h385494
  .jumptemplate target="_self"}]{#p35322036}
- [[RedSourceMap](redsourcemap.htm "RedSourceMap Property (MFMerge - Keigan Grid)"){#h385495
  .jumptemplate target="_self"}]{#p35322037}
- [[RedWeight](redweight.htm "RedWeight Property (MFMerge - Keigan Grid)"){#h385496
  .jumptemplate target="_self"}]{#p35322038}
- [[ResultMap](resultmap_kg_operationlibs_mfmergeobject_p.htm "ResultMap Property (MFMerge - Keigan Grid)"){#h385497
  .jumptemplate target="_self"}]{#p35322039}

The properties of the MFMerge object provide the following information
and controls:

- [Specify the level of precision or channel depth used in the output
  map.]{#p35322041}
- [Shift all values in a specified input map by a given
  amount.]{#p35322042}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35322043}
- [Define the output map.]{#p35322044}
- [Specify the input maps.]{#p35322045}
- [Specify a weighting factor to apply to the values of a specified
  input map.]{#p35322046}

## Methods {#p35322047 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfmergeobject_m.htm "Execute Method (MFMerge - Keigan Grid)"){#h385498
  .jumptemplate target="_self"}]{#p35322048}

The Execute methods results in a new map being created according to the
properties of the MFMerge object.

## Remarks {#p35322050 .heading2 fragmentid="146480"}

The Merge operation is used to create either false or true color
composites from remote sensing imagery

## Sample Form Layout and Code {#p35322052 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFMerge object.

This form is an example interface for the object:

![](385484.gif){#f385484 .embeddedgiffiletemplate height="212"
width="510" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfmergeobject_m.htm "Execute Method (MFMerge - Keigan Grid)"){#h385498_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35322057 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35322058 .preformatted-small fragmentid="1368525"}
'cboRed is a combo box populated with map names from the m_MapLayers object
```

``` {#p35322059 .preformatted-small fragmentid="1368526"}
'cboGreen is a combo box populated with map names from the m_MapLayers object
```

``` {#p35322060 .preformatted-small fragmentid="1368527"}
'cboBlue is a combo box populated with map names from the m_MapLayers object
```

``` {#p35322061 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35322062 .preformatted-small fragmentid="1366751"}
'setup variables
```

``` {#p35322063 .preformatted-small fragmentid="1366752"}
Dim count As Integer
```

``` {#p35322064 .preformatted-small fragmentid="1366753"}
Dim mapNum As Long
```

``` {#p35322065 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35322066 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35322067 .preformatted-small fragmentid="1368528"}
Dim opMerge As MFMerge
```

``` {#p35322068 .preformatted-small fragmentid="1368529"}
Set opMerge = New MFMerge
```

``` {#p35322069 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35322070 .preformatted-small fragmentid="1368530"}
'Set the The Red map and the offset and Percentage for the op
```

``` {#p35322071 .preformatted-small fragmentid="1368531"}
If Not cboRed.Text = "(none)" Then
```

``` {#p35322072 .preformatted-small fragmentid="1368532"}
    'The map layer
```

``` {#p35322073 .preformatted-small fragmentid="1368533"}
    Set opMerge.RedSourceMap = m_MapLayers.Item(cboRed.ListIndex).Map
```

``` {#p35322074 .preformatted-small fragmentid="1368534"}
    'The offset for that map layer
```

``` {#p35322075 .preformatted-small fragmentid="1368535"}
    If txtRedOff  "" And IsNumeric(txtRedOff) Then
```

``` {#p35322076 .preformatted-small fragmentid="1368536"}
        opMerge.RedOffset = CLng(txtRedOff)
```

``` {#p35322077 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35322078 .preformatted-small fragmentid="1368537"}
    'The percentage for that map layer
```

``` {#p35322079 .preformatted-small fragmentid="1368538"}
    If txtRedPer  "" And IsNumeric(txtRedPer) Then
```

``` {#p35322080 .preformatted-small fragmentid="1368539"}
        opMerge.RedWeight = Val(txtRedPer)
```

``` {#p35322081 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35322082 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35322083 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35322084 .preformatted-small fragmentid="1368540"}
'Set the The Green map and the offset and Percentage for the op
```

``` {#p35322085 .preformatted-small fragmentid="1368541"}
If Not cboGreen.Text = "(none)" Then
```

``` {#p35322086 .preformatted-small fragmentid="1368532"}
    'The map layer
```

``` {#p35322087 .preformatted-small fragmentid="1368542"}
    Set opMerge.GreenSourceMap = m_MapLayers.Item(cboGreen.ListIndex).Map
```

``` {#p35322088 .preformatted-small fragmentid="1368534"}
    'The offset for that map layer
```

``` {#p35322089 .preformatted-small fragmentid="1368543"}
    If txtGreenOff  "" And IsNumeric(txtGreenOff) Then
```

``` {#p35322090 .preformatted-small fragmentid="1368544"}
        opMerge.GreenOffset = CLng(txtRedOff)
```

``` {#p35322091 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35322092 .preformatted-small fragmentid="1368537"}
    'The percentage for that map layer
```

``` {#p35322093 .preformatted-small fragmentid="1368545"}
    If txtGreenPer  "" And IsNumeric(txtGreenPer) Then
```

``` {#p35322094 .preformatted-small fragmentid="1368546"}
        opMerge.GreenWeight = Val(txtGreenPer)
```

``` {#p35322095 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35322096 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35322097 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35322098 .preformatted-small fragmentid="1368547"}
'Set the The Blue map and the offset and Percentage for the op
```

``` {#p35322099 .preformatted-small fragmentid="1368548"}
If Not cboBlue.Text = "(none)" Then
```

``` {#p35322100 .preformatted-small fragmentid="1368532"}
    'The map layer
```

``` {#p35322101 .preformatted-small fragmentid="1368549"}
    Set opMerge.BlueSourceMap = m_MapLayers.Item(cboBlue.ListIndex).Map
```

``` {#p35322102 .preformatted-small fragmentid="1368534"}
    'The offset for that map layer
```

``` {#p35322103 .preformatted-small fragmentid="1368550"}
    If txtBlueOff  "" And IsNumeric(txtBlueOff) Then
```

``` {#p35322104 .preformatted-small fragmentid="1368551"}
        opMerge.BlueOffset = CLng(txtBlueOff)
```

``` {#p35322105 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35322106 .preformatted-small fragmentid="1368537"}
    'The percentage for that map layer
```

``` {#p35322107 .preformatted-small fragmentid="1368552"}
    If txtBluePer  "" And IsNumeric(txtBluePer) Then
```

``` {#p35322108 .preformatted-small fragmentid="1368553"}
        opMerge.BlueWeight = Val(txtBluePer)
```

``` {#p35322109 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35322110 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35322111 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35322112 .preformatted-small fragmentid="1368554"}
'Set the bits per channel property
```

``` {#p35322113 .preformatted-small fragmentid="1368555"}
opMerge.BitsPerChannel = CInt(cboPrecision.Text)
```

``` {#p35322114 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35322115 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35322116 .preformatted-small fragmentid="1368556"}
opMerge.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
