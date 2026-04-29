### KGCurvature Object (Keigan Grid) {#t381901 .heading3}

The KGCurvature object creates a new map in which the value of each cell
represents surface curvature (change of surface slope with respect to
distance) at that point, either in the downslope or across-slope
direction. The operation is intended for use with continuous surface
data such as a Digital Elevation Model (DEM).

The KGCurvature object is based on the work of Zevenbergen and Thorne
(*Quantitative Analysis of Land Surface Topography*, Earth Surface
Processes and Landforms, vol. 12, 1987). For each cell of the input
layer, curvature is calculated within a 3-cell by 3-cell window. A
surface is fitted to the nine elevation values, and the gradient and
aspect of the steepest slope through the center cell is determined.
Using this as input, curvature at the center cell is computed as the
rate of change of the slope with respect to distance, either in the
direction of the steepest slope, or transverse to it.

## Properties {#p35261372 .heading2 fragmentid="900"}

- [[CalculationType](calculationtype.htm "CalculationType Property (KGCurvature - Keigan Grid)"){#h384962
  .jumptemplate target="_self"}]{#p35261373}
- [[EncodeConcaveProfilesWith](encodeconcaveprofileswith.htm "EncodeConcaveProfilesWith Property (KGCurvature - Keigan Grid)"){#h384963
  .jumptemplate target="_self"}]{#p35261374}
- [[ProgressIndicator](progressindicator_kg_operationlibs_kgcurvature_p.htm "ProgressIndicator Property (KGCurvature - Keigan Grid)"){#h384964
  .jumptemplate target="_self"}]{#p35261375}
- [[ResultMap](resultmap_kg_operationlibs_kgcurvature_p.htm "ResultMap Property (KGCurvature - Keigan Grid)"){#h384965
  .jumptemplate target="_self"}]{#p35261376}
- [[SourceMap](sourcemap_kg_operationlibs_kgcurvature_p.htm "SourceMap Property (KGCurvature - Keigan Grid)"){#h384966
  .jumptemplate target="_self"}]{#p35261377}

The properties of the KGCurvature object provide the following
information and controls:

- [Specify the slope direction, planiform or profile, to determine
  curvature values.]{#p35261379}
- [Specify whether concave curvature values are negative or
  positve..]{#p35261380}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35261381}
- [Define the output map.]{#p35261382}
- [Specify the input map.]{#p35261383}

## Methods {#p35261384 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_kgcurvature_m.htm "Execute Method (KGCurvature - Keigan Grid)"){#h384967
  .jumptemplate target="_self"}]{#p35261385}

The Execute method results in a new map created according to the
properties of the KGCurvature object.

## Remarks {#p35261387 .heading2 fragmentid="146480"}

The KGCurvature object computes either the profile, or the planiform,
curvature of a surface. Surface curvature affects many terrain
processes, and is used in evaluating slope stability, the movement of
water over a surface, as part of soil erosion and non-point source
pollution models, and in predicting snow and water accumulation. In
particular, profile curvature affects the acceleration and deceleration,
and planform curvature the convergence and divergence, of fluid flow
over a surface.

## Sample Form Layout and Code {#p35261389 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the KGCurvature object. The GUI
in the latest MFcontainer has changed from what is shown below. The
example below demonstrates how to generate a kernel map when no kernel
layer is available.

This form is an example interface for the object:

![](384960.gif){#f384960 .embeddedgiffiletemplate height="177"
width="409" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_kgcurvature_m.htm "Execute Method (KGCurvature - Keigan Grid)"){#h384967_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35261394 .preformatted-small fragmentid="1366507"}
m_MapLayers is a MFRasterLayers object holding a collection 
```

``` {#p35261395 .preformatted-small fragmentid="1366508"}
' of map layers
```

``` {#p35261396 .preformatted-small fragmentid="120030"}
'
```

``` {#p35261397 .preformatted-small fragmentid="1366509"}
' cboSurfaceMap is a combo box populated with map names from
```

``` {#p35261398 .preformatted-small fragmentid="1366510"}
' the m_MapLayers object
```

``` {#p35261399 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35261400 .preformatted-small fragmentid="1"}
```

``` {#p35261401 .preformatted-small fragmentid="1366512"}
Private Sub cmdExecute_Click()
```

``` {#p35261402 .preformatted-small fragmentid="1"}
```

``` {#p35261403 .preformatted-small fragmentid="425442"}
    On Error GoTo ErrorHandler
```

``` {#p35261404 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261405 .preformatted-small fragmentid="1366513"}
    Dim opCurvature As KGCurvature
```

``` {#p35261406 .preformatted-small fragmentid="1366514"}
    Set opCurvature = New KGCurvature
```

``` {#p35261407 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261408 .preformatted-small fragmentid="1366515"}
    'set the map property for the operation
```

``` {#p35261409 .preformatted-small fragmentid="1366516"}
    Set opCurvature.SourceMap = m_MapLayers.Item(cboSurfaceMap.ListIndex + 1).Map
```

``` {#p35261410 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261411 .preformatted-small fragmentid="1366517"}
    If optNeg.value = True Then
```

``` {#p35261412 .preformatted-small fragmentid="1366518"}
        opCurvature.EncodeConcaveProfilesWith = kgNegativeValues
```

``` {#p35261413 .preformatted-small fragmentid="492483"}
    Else
```

``` {#p35261414 .preformatted-small fragmentid="1366519"}
        opCurvature.EncodeConcaveProfilesWith = kgPositiveValues
```

``` {#p35261415 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35261416 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261417 .preformatted-small fragmentid="1366520"}
    If optProfile.value = True Then
```

``` {#p35261418 .preformatted-small fragmentid="1366521"}
        opCurvature.CalculationType = kgProfileCurvature
```

``` {#p35261419 .preformatted-small fragmentid="492483"}
    Else
```

``` {#p35261420 .preformatted-small fragmentid="1366522"}
        opCurvature.CalculationType = kgPlanformCurvature
```

``` {#p35261421 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35261422 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261423 .preformatted-small fragmentid="1366523"}
    ' set progress indicator object to us
```

``` {#p35261424 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261425 .preformatted-small fragmentid="1366524"}
    Set opCurvature.ProgressIndicator = Me
```

``` {#p35261426 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261427 .preformatted-small fragmentid="1366525"}
    ' set cursor and status label
```

``` {#p35261428 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261429 .preformatted-small fragmentid="1366526"}
    Me.MousePointer = vbArrowHourglass
```

``` {#p35261430 .preformatted-small fragmentid="1366527"}
    m_ProgLabel.Caption = c_StatusLabel
```

``` {#p35261431 .preformatted-small fragmentid="1366528"}
    DoEvents
```

``` {#p35261432 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261433 .preformatted-small fragmentid="1366529"}
    '***  Execute operation ***
```

``` {#p35261434 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261435 .preformatted-small fragmentid="1366530"}
    opCurvature.Execute
```

``` {#p35261436 .preformatted-small fragmentid="1"}
```

``` {#p35261437 .preformatted-small fragmentid="1366531"}
   ' if there was a cancel - exit
```

``` {#p35261438 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261439 .preformatted-small fragmentid="1366532"}
    If bIsCancel Then GoTo NormalExit
```

``` {#p35261440 .preformatted-small fragmentid="1366533"}
    Me.MousePointer = vbDefault
```

``` {#p35261441 .preformatted-small fragmentid="10360"}
 
```

``` {#p35261442 .preformatted-small fragmentid="1366534"}
    If Not opCurvature.ResultMap Is Nothing Then
```

``` {#p35261443 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261444 .preformatted-small fragmentid="1366535"}
        ColourMap opCurvature.ResultMap
```

``` {#p35261445 .preformatted-small fragmentid="1366536"}
        Set m_Result = opCurvature.ResultMap
```

``` {#p35261446 .preformatted-small fragmentid="50476"}
         
```

``` {#p35261447 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35261448 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261449 .preformatted-small fragmentid="1366537"}
NormalExit:
```

``` {#p35261450 .preformatted-small fragmentid="1366538"}
    Set opCurvature = Nothing
```

``` {#p35261451 .preformatted-small fragmentid="1366539"}
    Unload Me
```

``` {#p35261452 .preformatted-small fragmentid="425516"}
    Exit Sub
```

``` {#p35261453 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261454 .preformatted-small fragmentid="425517"}
ErrorHandler:
```

``` {#p35261455 .preformatted-small fragmentid="1366540"}
    MsgBox "Errors Occurred: " & Err.Description
```

``` {#p35261456 .preformatted-small fragmentid="1366541"}
    Resume NormalExit
```

``` {#p35261457 .preformatted-small fragmentid="12742"}
    
```

``` {#p35261458 .preformatted-small fragmentid="73224"}
End Sub
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
