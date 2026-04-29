### KGIncrementalVolume Object (Keigan Grid) {#t381923 .heading3}

The **KGIncrementalVolume** object computes, for each cell of a
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997
.jumptemplate target="_self"} surface layer, the volume between that
**surface layer** and a **cartographic plane** defined by either a
constant elevation **value (defined by the**
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998
.jumptemplate target="_self"} **property)** or by the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999
.jumptemplate target="_self"} property. Use **the KGIncrementalVolume**
object for **cut and fill applications**.

The
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997_2
.jumptemplate target="_self"} is characterized at the subcell level
using the facet scheme presented by C. Dana Tomlin in *Geographic
Information Systems and Cartographic Modeling* (published by
Prentice-Hall, Englewood Cliffs, NJ, 1990, pp. 35, 107 - 109, (see
figure). A vector is drawn from the center of the cell on the
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997_3
.jumptemplate target="_self"} surface layer for which the volume is to
be calculated to the centers of the eight surrounding cells. The cell
edges are then moved up or down to connect these vectors and make eight
subcell facets (refer to figure below).

![](384994.gif){#f384994 .embeddedgiffiletemplate height="387"
width="625" vspace="0" hspace="0" align="bottom" border="0"}

[(Based on Tomlin, p. 108, Figure 5-6. Each cell of the surface layer is
divided into eight facets and is then intersected with the corresponding
cell of the cartographic plane layer. A volume above (Vi) and below
(Vi\') each facet is then calculated and summed (V) as per the formula
above).]{.small}

The facets are then projected onto the corresponding cells of the
cartographic plane, defined either by the
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_2
.jumptemplate target="_self"} property or the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_2
.jumptemplate target="_self"} property, and volumes are calculated for
the space above and/or below each facet and the cartographic plane. The
KGIncrementalVolume object computes the volume of each facet as the size
of the polyhedron directly below the facet and above the cartographic
plane, minus the size of the polyhedron directly above the surficial
facets and below the cartographic plane. Facets will be either entirely
above, entirely below, or intersecting with the cartographic plane (see
Tomlin, p. 108)

Therefore, each facet has two potential volumes: Vi and Vi\' where i is
the facet number. Vi are the volumes above the cartographic plane and
Vi\' are the volumes below the cartographic planes. The incremental
volume (V) for each cell then is:

V = [S]{.symbols}Vi - [S]{.symbols}Vi\'

If [S]{.symbols}Vi - [S]{.symbols}Vi\' is negative, the volume is below
the cartographic plane.

If [S]{.symbols}Vi - [S]{.symbols}Vi\' is positive, the volume is above
the cartographic plane.

Each output value is the volume associated with each Non-VOID cell in
the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_3
.jumptemplate target="_self"} or with every cell in the
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997_4
.jumptemplate target="_self"} if the
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_3
.jumptemplate target="_self"} property is used. Depending on the
[VolumeType](yolumetype.htm "VolumeType Property (KGIncrementalVolume - Keigan Grid)"){#h385000
.jumptemplate target="_self"} specified, output values can be the volume
both above and below the cartographic plane/source map, the volume below
the cartographic plane/source map, or the volume above the cartographic
plane/source map.

## Properties {#p35262851 .heading2 fragmentid="900"}

- [[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_4
  .jumptemplate target="_self"}]{#p35262852}
- [[ProgressIndicator](progressindicator_kg_operationlibs_kgincrementalvolume_p.htm "ProgressIndicator Property (KGIncrementalVolume - Keigan Grid)"){#h385001
  .jumptemplate target="_self"}]{#p35262853}
- [[ResultMap](resultmap_kg_operationlibs_kgincrementalvolume_p.htm "ResultMap Property (KGIncrementalVolume - Keigan Grid)"){#h385002
  .jumptemplate target="_self"}]{#p35262854}
- [[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_4
  .jumptemplate target="_self"}]{#p35262855}
- [[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997_5
  .jumptemplate target="_self"}]{#p35262856}
- [[VolumeType](yolumetype.htm "VolumeType Property (KGIncrementalVolume - Keigan Grid)"){#h385000_2
  .jumptemplate target="_self"}]{#p35262857}

The properties of the KGIncrementalVolume object provide the following
information and controls:

- [Specify a constant elevation value relative to the same datum as the
  surface elevation layer for which volume above and/or below will be
  calculated.]{#p35262859}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35262860}
- [Define the output map.]{#p35262861}
- [Specify a cartographic plane map where each non-VOID cell represents
  an elevation relative to the same datum as the surface elevation layer
  for which volume above and/or below will be calculated.]{#p35262862}
- [Specify a map of elevation data.]{#p35262863}
- [Specify the output type: volume above and below, volume above, or
  volume below.]{#p35262864}

## Methods {#p35262865 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_kgincrementalvolume_m.htm "Execute Method (KGIncrementalVolume - Keigan Grid)"){#h385003
  .jumptemplate target="_self"}]{#p35262866}

The Execute method results in a new map created according to the
properties of the KGIncrementalVolume object.

## Remarks {#p35262868 .heading2 fragmentid="146480"}

The
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_5
.jumptemplate target="_self"} prperty and the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_5
.jumptemplate target="_self"} property are mutually exclusive.

## Sample Form Layout and Code {#p35262870 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFIncrementalArea object.

This form is an example interface for the object:

![](384995.gif){#f384995 .embeddedgiffiletemplate height="280"
width="534" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_kgincrementalvolume_m.htm "Execute Method (KGIncrementalVolume - Keigan Grid)"){#h385003_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35262875 .preformatted-small fragmentid="1366507"}
m_MapLayers is a MFRasterLayers object holding a collection 
```

``` {#p35262876 .preformatted-small fragmentid="1366508"}
' of map layers
```

``` {#p35262877 .preformatted-small fragmentid="120030"}
'
```

``` {#p35262878 .preformatted-small fragmentid="1366509"}
' cboSurfaceMap is a combo box populated with map names from
```

``` {#p35262879 .preformatted-small fragmentid="1366510"}
' the m_MapLayers object
```

``` {#p35262880 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35262881 .preformatted-small fragmentid="1"}
```

``` {#p35262882 .preformatted-small fragmentid="1366512"}
Private Sub cmdExecute_Click()
```

``` {#p35262883 .preformatted-small fragmentid="1"}
```

``` {#p35262884 .preformatted-small fragmentid="425442"}
    On Error GoTo ErrorHandler
```

``` {#p35262885 .preformatted-small fragmentid="1366586"}
    Dim objResultMap As MFMap
```

``` {#p35262886 .preformatted-small fragmentid="1366587"}
    Dim objAreaMap As MFMap
```

``` {#p35262887 .preformatted-small fragmentid="1366588"}
    Dim objScore As MFScore
```

``` {#p35262888 .preformatted-small fragmentid="1"}
```

``` {#p35262889 .preformatted-small fragmentid="1366589"}
    'create the operation object
```

``` {#p35262890 .preformatted-small fragmentid="1366590"}
    Dim opIncVol As KGINCREMENTALVOLUMELib.KGIncrementalVolume
```

``` {#p35262891 .preformatted-small fragmentid="1366591"}
    Set opIncVol = New KGINCREMENTALVOLUMELib.KGIncrementalVolume
```

``` {#p35262892 .preformatted-small fragmentid="1"}
```

``` {#p35262893 .preformatted-small fragmentid="1366592"}
    'set the SurfaceMap property
```

``` {#p35262894 .preformatted-small fragmentid="1366593"}
    Dim idx As Long
```

``` {#p35262895 .preformatted-small fragmentid="1366594"}
    Set opIncVol.SurfaceMap = New MFMap
```

``` {#p35262896 .preformatted-small fragmentid="1366595"}
    Set opIncVol.SurfaceMap = m_MapLayers.Item(cboSurfaceMap.ListIndex + 1).Map
```

``` {#p35262897 .preformatted-small fragmentid="1366596"}
                   
```

``` {#p35262898 .preformatted-small fragmentid="1366597"}
    'set the cartographic plane or source map property as directed by options
```

``` {#p35262899 .preformatted-small fragmentid="1366598"}
    If optCartoPlane Then
```

``` {#p35262900 .preformatted-small fragmentid="1366599"}
        Set opIncVol.CartographicPlane = New MFDistance
```

``` {#p35262901 .preformatted-small fragmentid="1366600"}
        'opIncVol.CartographicPlane.Magnitude = CDbl(theForm.txtCartoVal.Text)
```

``` {#p35262902 .preformatted-small fragmentid="1366601"}
        opIncVol.CartographicPlane.Magnitude = CSng(txtCartoVal.Text)
```

``` {#p35262903 .preformatted-small fragmentid="1366602"}
        opIncVol.CartographicPlane.units = GetMeasurementUnits(cboCartoUnits)
```

``` {#p35262904 .preformatted-small fragmentid="1366603"}
    ElseIf optSubsurface Then
```

``` {#p35262905 .preformatted-small fragmentid="1366604"}
        Dim SourceIdx As Long
```

``` {#p35262906 .preformatted-small fragmentid="1366605"}
        Set opIncVol.SourceMap = New MFMap
```

``` {#p35262907 .preformatted-small fragmentid="1366606"}
        Set opIncVol.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35262908 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35262909 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262910 .preformatted-small fragmentid="1366607"}
    'set the VolumeType property as directed by options
```

``` {#p35262911 .preformatted-small fragmentid="1366608"}
    If optType(0) Then
```

``` {#p35262912 .preformatted-small fragmentid="1366609"}
        opIncVol.VolumeType = kgVolume
```

``` {#p35262913 .preformatted-small fragmentid="1366610"}
    ElseIf optType(1) Then
```

``` {#p35262914 .preformatted-small fragmentid="1366611"}
        opIncVol.VolumeType = kgVolumeAbove
```

``` {#p35262915 .preformatted-small fragmentid="1366612"}
    ElseIf optType(2) Then
```

``` {#p35262916 .preformatted-small fragmentid="1366613"}
        opIncVol.VolumeType = kgVolumeBelow
```

``` {#p35262917 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35262918 .preformatted-small fragmentid="17158"}
        
```

``` {#p35262919 .preformatted-small fragmentid="1366614"}
    'execute!
```

``` {#p35262920 .preformatted-small fragmentid="1366615"}
    Set opIncVol.ProgressIndicator = Me
```

``` {#p35262921 .preformatted-small fragmentid="1366526"}
    Me.MousePointer = vbArrowHourglass
```

``` {#p35262922 .preformatted-small fragmentid="1366527"}
    m_ProgLabel.Caption = c_StatusLabel
```

``` {#p35262923 .preformatted-small fragmentid="1366528"}
    DoEvents
```

``` {#p35262924 .preformatted-small fragmentid="1"}
```

``` {#p35262925 .preformatted-small fragmentid="1366616"}
    opIncVol.Execute
```

``` {#p35262926 .preformatted-small fragmentid="1"}
```

``` {#p35262927 .preformatted-small fragmentid="1366561"}
    ' if there was a cancel - exit
```

``` {#p35262928 .preformatted-small fragmentid="1366617"}
    If bIsCancel Or (opIncVol.ResultMap Is Nothing) Then GoTo NormalExit
```

``` {#p35262929 .preformatted-small fragmentid="1"}
```

``` {#p35262930 .preformatted-small fragmentid="1366533"}
    Me.MousePointer = vbDefault
```

``` {#p35262931 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262932 .preformatted-small fragmentid="1366618"}
    'Now, if necessary, total by areas:
```

``` {#p35262933 .preformatted-small fragmentid="1366619"}
        'the user has selected to produce the zone perimeter
```

``` {#p35262934 .preformatted-small fragmentid="1366620"}
    Set objResultMap = opIncVol.ResultMap
```

``` {#p35262935 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262936 .preformatted-small fragmentid="1366621"}
    If optReturnType(1).value Then
```

``` {#p35262937 .preformatted-small fragmentid="1366622"}
        Set objAreaMap = Nothing
```

``` {#p35262938 .preformatted-small fragmentid="17158"}
        
```

``` {#p35262939 .preformatted-small fragmentid="1366623"}
        If Not objAreaMap Is Nothing Then
```

``` {#p35262940 .preformatted-small fragmentid="1366624"}
            Set objScore = New MFScore
```

``` {#p35262941 .preformatted-small fragmentid="1366625"}
            With objScore
```

``` {#p35262942 .preformatted-small fragmentid="1366626"}
                Set .ProgressIndicator = Me
```

``` {#p35262943 .preformatted-small fragmentid="1366627"}
                Set .SourceMap = opIncVol.ResultMap
```

``` {#p35262944 .preformatted-small fragmentid="1366628"}
                Set .ZoneMap = MakeMFScoreZoneMap(objAreaMap)
```

``` {#p35262945 .preformatted-small fragmentid="1366629"}
                .ScoreStatistic = mfScoreTotal
```

``` {#p35262946 .preformatted-small fragmentid="1366630"}
                .Execute
```

``` {#p35262947 .preformatted-small fragmentid="1366631"}
            End With
```

``` {#p35262948 .preformatted-small fragmentid="1366632"}
            Set objResultMap = objScore.ResultMap
```

``` {#p35262949 .preformatted-small fragmentid="425489"}
        End If
```

``` {#p35262950 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35262951 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262952 .preformatted-small fragmentid="1366633"}
    ConvertVolume objResultMap, opIncVol.ResultMap.Cells.units
```

``` {#p35262953 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262954 .preformatted-small fragmentid="1366634"}
    If Not objResultMap Is Nothing Then
```

``` {#p35262955 .preformatted-small fragmentid="1"}
```

``` {#p35262956 .preformatted-small fragmentid="1366635"}
        ColourMap objResultMap
```

``` {#p35262957 .preformatted-small fragmentid="1366636"}
        Set m_Result = objResultMap
```

``` {#p35262958 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35262959 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262960 .preformatted-small fragmentid="1366537"}
NormalExit:
```

``` {#p35262961 .preformatted-small fragmentid="1366637"}
    On Error GoTo 0
```

``` {#p35262962 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262963 .preformatted-small fragmentid="1366638"}
    'Reset the attributes to nothing
```

``` {#p35262964 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262965 .preformatted-small fragmentid="1366639"}
    If Not opIncVol Is Nothing Then
```

``` {#p35262966 .preformatted-small fragmentid="1366640"}
        If Not opIncVol.ResultMap Is Nothing Then
```

``` {#p35262967 .preformatted-small fragmentid="1366641"}
            Set opIncVol.ResultMap = Nothing
```

``` {#p35262968 .preformatted-small fragmentid="425489"}
        End If
```

``` {#p35262969 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262970 .preformatted-small fragmentid="1366642"}
        If Not opIncVol.SourceMap Is Nothing Then
```

``` {#p35262971 .preformatted-small fragmentid="1366643"}
            Set opIncVol.SourceMap = Nothing
```

``` {#p35262972 .preformatted-small fragmentid="425489"}
        End If
```

``` {#p35262973 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262974 .preformatted-small fragmentid="1366644"}
        If Not opIncVol.SurfaceMap Is Nothing Then
```

``` {#p35262975 .preformatted-small fragmentid="1366645"}
            Set opIncVol.SurfaceMap = Nothing
```

``` {#p35262976 .preformatted-small fragmentid="425489"}
        End If
```

``` {#p35262977 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262978 .preformatted-small fragmentid="1366646"}
        If Not opIncVol.CartographicPlane Is Nothing Then Set opIncVol.CartographicPlane = Nothing
```

``` {#p35262979 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262980 .preformatted-small fragmentid="1366647"}
        If Not opIncVol Is Nothing Then Set opIncVol = Nothing
```

``` {#p35262981 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35262982 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262983 .preformatted-small fragmentid="1366539"}
    Unload Me
```

``` {#p35262984 .preformatted-small fragmentid="425516"}
    Exit Sub
```

``` {#p35262985 .preformatted-small fragmentid="1"}
```

``` {#p35262986 .preformatted-small fragmentid="425517"}
ErrorHandler:
```

``` {#p35262987 .preformatted-small fragmentid="1366540"}
    MsgBox "Errors Occurred: " & Err.Description
```

``` {#p35262988 .preformatted-small fragmentid="1366541"}
    Resume NormalExit
```

``` {#p35262989 .preformatted-small fragmentid="12742"}
    
```

``` {#p35262990 .preformatted-small fragmentid="73224"}
End Sub
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
