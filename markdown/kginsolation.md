### KGInsolation Object (Keigan Grid) {#t381935 .heading3}

The KGInsolation object uses as input a map of surface elevation data
and creates an output map in which the value of each cell is the
potential incident solar radiation in Watts\*m\^-2 (Watts per meter
squared). When the time and date information input to the KGInsolation
object are such that the sun would be below the horizon, the
[ResultMap](resultmap_kg_operationlibs_kginsolation_p.htm "ResultMap Property (KGInsolation - Keigan Grid)"){#h385017
.jumptemplate target="_self"} is a layer of cells with value \"0,\"
indicating no solar input. The maximum possible output value is
\"1366.1\".

In order to execute the KGInsolation object, the
[GradeMap](gradetmap.htm "GradeMap Property (KGInsolation - Keigan Grid)"){#h385018
.jumptemplate target="_self"},
[LatLongGeometry](latlonggeometry.htm "LatLongGeometry Property (KGInsolation - Keigan Grid)"){#h385019
.jumptemplate target="_self"},
[OrientMap](orientmap.htm "OrientMap Property (KGInsolation - Keigan Grid)"){#h385020
.jumptemplate target="_self"},
[SourceMap](sourcemap_kg_operationlibs_kginsolation_p.htm "SourceMap Property (KGInsolation - Keigan Grid)"){#h385021
.jumptemplate target="_self"}, and
[UTC](utc.htm "UTC Property (KGInsolation - Keigan Grid)"){#h385022
.jumptemplate target="_self"} properties must be defined. Note: if your
SourceMap and GradeMap geometries are other than LatLong, you will have
to convert it yourself before using the object.

## Properties {#p35263506 .heading2 fragmentid="900"}

- [[GradeMap](gradetmap.htm "GradeMap Property (KGInsolation - Keigan Grid)"){#h385018_2
  .jumptemplate target="_self"}]{#p35263507}
- [[LatLongGeometry](latlonggeometry.htm "LatLongGeometry Property (KGInsolation - Keigan Grid)"){#h385019_2
  .jumptemplate target="_self"}]{#p35263508}
- [[OrientMap](orientmap.htm "OrientMap Property (KGInsolation - Keigan Grid)"){#h385020_2
  .jumptemplate target="_self"}]{#p35263509}
- [[ProgressIndicator](progressindicator_kg_operationlibs_kginsolation_p.htm "ProgressIndicator Property (KGInsolation - Keigan Grid)"){#h385023
  .jumptemplate target="_self"}]{#p35263510}
- [[ResultMap](resultmap_kg_operationlibs_kginsolation_p.htm "ResultMap Property (KGInsolation - Keigan Grid)"){#h385017_2
  .jumptemplate target="_self"}]{#p35263511}
- [[SourceMap](sourcemap_kg_operationlibs_kginsolation_p.htm "SourceMap Property (KGInsolation - Keigan Grid)"){#h385021_2
  .jumptemplate target="_self"}]{#p35263512}
- [[UTC](utc.htm "UTC Property (KGInsolation - Keigan Grid)"){#h385022_2
  .jumptemplate target="_self"}]{#p35263513}

The properties of the KGInsolation object provide the following
information and controls:

- [Specifies a map layer that is the result of the
  [MFGrade](mfgrade.htm "MFGrade Object (Keigan Grid)"){#h384921
  .jumptemplate target="_self"} object.]{#p35263515}
- [Specifies the name of the MFGeometry from the
  [SourceMap](sourcemap_kg_operationlibs_kginsolation_p.htm "SourceMap Property (KGInsolation - Keigan Grid)"){#h385021_3
  .jumptemplate target="_self"} that contains an unprojected Latitude
  and Longitude coordinate system.]{#p35263516}
- [Specifies a map layer that is the result of the
  [MFOrient](mforient.htm "MFOrient Object (Keigan Grid)"){#h384931
  .jumptemplate target="_self"} object.]{#p35263517}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35263518}
- [Identify the input map.]{#p35263519}
- [Identify the results map.]{#p35263520}
- [Specifies the date and time as a Universal Time Coordinated (UTC)
  time.]{#p35263521}

## Methods {#p35263522 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_kginsolation_m.htm "Execute Method (KGInsolation - Keigan Grid)"){#h385024
  .jumptemplate target="_self"}]{#p35263523}

The Execute method results in a new map created according to the
properties of the KGInsolation object.

## Remarks {#p35263525 .heading2 fragmentid="146480"}

The results of the KGInsolation object can be used to determine the
maximum possible solar radiation for each cell for the given date and
time. Cloud cover information can be used to attenuate the values. This
object is useful for predicting solar input for agriculture,
reconstructing lighting conditions, or creating shaded relief maps for
specific dates and times.

## Sample Form Layout and Code {#p35263527 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the KGInsolation object.

This form is an example interface for the object:

![](385015.gif){#f385015 .embeddedgiffiletemplate height="239"
width="466" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_kginsolation_m.htm "Execute Method (KGInsolation - Keigan Grid)"){#h385024_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35263532 .preformatted-small fragmentid="1366507"}
m_MapLayers is a MFRasterLayers object holding a collection 
```

``` {#p35263533 .preformatted-small fragmentid="1366508"}
' of map layers
```

``` {#p35263534 .preformatted-small fragmentid="120030"}
'
```

``` {#p35263535 .preformatted-small fragmentid="1366509"}
' cboSurfaceMap is a combo box populated with map names from
```

``` {#p35263536 .preformatted-small fragmentid="1366510"}
' the m_MapLayers object
```

``` {#p35263537 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35263538 .preformatted-small fragmentid="1"}
```

``` {#p35263539 .preformatted-small fragmentid="1366512"}
Private Sub cmdExecute_Click()
```

``` {#p35263540 .preformatted-small fragmentid="1"}
```

``` {#p35263541 .preformatted-small fragmentid="425442"}
    On Error GoTo ErrorHandler
```

``` {#p35263542 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263543 .preformatted-small fragmentid="1366586"}
    Dim objResultMap As MFMap
```

``` {#p35263544 .preformatted-small fragmentid="1366587"}
    Dim objAreaMap As MFMap
```

``` {#p35263545 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263546 .preformatted-small fragmentid="1366660"}
    '''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35263547 .preformatted-small fragmentid="1366661"}
    'The Insolation operation requires a Grade Map and an Orient Map
```

``` {#p35263548 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263549 .preformatted-small fragmentid="1366662"}
    'Create Grade Map
```

``` {#p35263550 .preformatted-small fragmentid="1366663"}
    Dim opGrade As MFGrade
```

``` {#p35263551 .preformatted-small fragmentid="1366664"}
    Set opGrade = New MFGrade
```

``` {#p35263552 .preformatted-small fragmentid="1366665"}
    Set opGrade.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35263553 .preformatted-small fragmentid="1366666"}
    opGrade.GradeType = mfAverageSlope
```

``` {#p35263554 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263555 .preformatted-small fragmentid="1366523"}
    ' set progress indicator object to us
```

``` {#p35263556 .preformatted-small fragmentid="1366667"}
    Set opGrade.ProgressIndicator = Me
```

``` {#p35263557 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263558 .preformatted-small fragmentid="1366525"}
    ' set cursor and status label
```

``` {#p35263559 .preformatted-small fragmentid="1366526"}
    Me.MousePointer = vbArrowHourglass
```

``` {#p35263560 .preformatted-small fragmentid="1366527"}
    m_ProgLabel.Caption = c_StatusLabel
```

``` {#p35263561 .preformatted-small fragmentid="1366528"}
    DoEvents
```

``` {#p35263562 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263563 .preformatted-small fragmentid="1366668"}
    'Execute Grade Operation
```

``` {#p35263564 .preformatted-small fragmentid="1366669"}
    opGrade.Execute
```

``` {#p35263565 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263566 .preformatted-small fragmentid="1366670"}
    'Create Orient Map
```

``` {#p35263567 .preformatted-small fragmentid="1366671"}
    Dim opOrient As MFOrient
```

``` {#p35263568 .preformatted-small fragmentid="1366672"}
    Set opOrient = New MFOrient
```

``` {#p35263569 .preformatted-small fragmentid="1366673"}
    Set opOrient.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35263570 .preformatted-small fragmentid="1366674"}
    opOrient.Precise = True
```

``` {#p35263571 .preformatted-small fragmentid="29082"}
     
```

``` {#p35263572 .preformatted-small fragmentid="1366675"}
     ' set progress indicator object to us
```

``` {#p35263573 .preformatted-small fragmentid="1366676"}
    Set opOrient.ProgressIndicator = Me
```

``` {#p35263574 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263575 .preformatted-small fragmentid="1366525"}
    ' set cursor and status label
```

``` {#p35263576 .preformatted-small fragmentid="1366526"}
    Me.MousePointer = vbArrowHourglass
```

``` {#p35263577 .preformatted-small fragmentid="1366527"}
    m_ProgLabel.Caption = c_StatusLabel
```

``` {#p35263578 .preformatted-small fragmentid="1366528"}
    DoEvents
```

``` {#p35263579 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263580 .preformatted-small fragmentid="1366677"}
    'Execute Orient Operation
```

``` {#p35263581 .preformatted-small fragmentid="1366678"}
    opOrient.Execute
```

``` {#p35263582 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263583 .preformatted-small fragmentid="1366660"}
    '''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35263584 .preformatted-small fragmentid="31571"}
   
```

``` {#p35263585 .preformatted-small fragmentid="1366679"}
    'Perform the Insolation command
```

``` {#p35263586 .preformatted-small fragmentid="1366680"}
    Dim opInsolation As KGInsolation
```

``` {#p35263587 .preformatted-small fragmentid="1366681"}
    Set opInsolation = New KGInsolation
```

``` {#p35263588 .preformatted-small fragmentid="1366682"}
    Set opInsolation.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35263589 .preformatted-small fragmentid="1366683"}
    Set opInsolation.GradeMap = opGrade.ResultMap
```

``` {#p35263590 .preformatted-small fragmentid="1366684"}
    Set opInsolation.OrientMap = opOrient.ResultMap
```

``` {#p35263591 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263592 .preformatted-small fragmentid="1366685"}
    'this command will only work on maps that have a Lat/Long Geometries
```

``` {#p35263593 .preformatted-small fragmentid="1366686"}
    Set opInsolation.LatLongGeometry = opInsolation.SourceMap.Geometries.Item(1)
```

``` {#p35263594 .preformatted-small fragmentid="1366687"}
    If opInsolation.LatLongGeometry Is Nothing Then
```

``` {#p35263595 .preformatted-small fragmentid="1366688"}
        MsgBox "Souce map does not have a lat/long geometry."
```

``` {#p35263596 .preformatted-small fragmentid="1366689"}
        GoTo NormalExit
```

``` {#p35263597 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35263598 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263599 .preformatted-small fragmentid="1366690"}
    opInsolation.UTC = GetUTCTime()
```

``` {#p35263600 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263601 .preformatted-small fragmentid="1366523"}
    ' set progress indicator object to us
```

``` {#p35263602 .preformatted-small fragmentid="1366691"}
    Set opInsolation.ProgressIndicator = Me
```

``` {#p35263603 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263604 .preformatted-small fragmentid="1366525"}
    ' set cursor and status label
```

``` {#p35263605 .preformatted-small fragmentid="1366526"}
    Me.MousePointer = vbArrowHourglass
```

``` {#p35263606 .preformatted-small fragmentid="1366527"}
    m_ProgLabel.Caption = c_StatusLabel
```

``` {#p35263607 .preformatted-small fragmentid="1366528"}
    DoEvents
```

``` {#p35263608 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263609 .preformatted-small fragmentid="1366677"}
    'Execute Orient Operation
```

``` {#p35263610 .preformatted-small fragmentid="1366692"}
    opInsolation.Execute
```

``` {#p35263611 .preformatted-small fragmentid="1"}
```

``` {#p35263612 .preformatted-small fragmentid="1366562"}
    ' if successful - colour the map and set as result
```

``` {#p35263613 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263614 .preformatted-small fragmentid="1366693"}
     If Not opInsolation.ResultMap Is Nothing Then
```

``` {#p35263615 .preformatted-small fragmentid="1366694"}
        ColourMap opInsolation.ResultMap
```

``` {#p35263616 .preformatted-small fragmentid="1366695"}
        Set m_Result = opInsolation.ResultMap
```

``` {#p35263617 .preformatted-small fragmentid="1366696"}
        m_Result.Cells.units = mfNone
```

``` {#p35263618 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35263619 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263620 .preformatted-small fragmentid="1366537"}
NormalExit:
```

``` {#p35263621 .preformatted-small fragmentid="1366697"}
    Set opGrade = Nothing
```

``` {#p35263622 .preformatted-small fragmentid="1366698"}
    Set opOrient = Nothing
```

``` {#p35263623 .preformatted-small fragmentid="1366699"}
    Set opInsolation = Nothing
```

``` {#p35263624 .preformatted-small fragmentid="1366539"}
    Unload Me
```

``` {#p35263625 .preformatted-small fragmentid="425516"}
    Exit Sub
```

``` {#p35263626 .preformatted-small fragmentid="12742"}
    
```

``` {#p35263627 .preformatted-small fragmentid="425517"}
ErrorHandler:
```

``` {#p35263628 .preformatted-small fragmentid="1366540"}
    MsgBox "Errors Occurred: " & Err.Description
```

``` {#p35263629 .preformatted-small fragmentid="1366541"}
    Resume NormalExit
```

``` {#p35263630 .preformatted-small fragmentid="73224"}
End Sub
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
