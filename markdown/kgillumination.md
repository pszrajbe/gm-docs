### KGIllumination Object (Keigan Grid) {#t381913 .heading3}

The KGIllumination object is designed to make a shaded relief model from
a Digital Elevation Model (DEM) from any lighting angle above the
horizon. A \"standard\" shaded relief model can be made with the
[Azimuth](azimuth_kg_operationlibs_kgillumination_p.htm "Azimuth Property (KGIllumination - Keigan Grid)"){#h384981
.jumptemplate target="_self"} property set to 315 and the
[Elevation](elevation.htm "Elevation Property (KGIllumination - Keigan Grid)"){#h384982
.jumptemplate target="_self"} property set to 45.

In order to execute the KGIllumination object, the
[Azimuth](azimuth_kg_operationlibs_kgillumination_p.htm "Azimuth Property (KGIllumination - Keigan Grid)"){#h384981_2
.jumptemplate target="_self"},
[Elevation](elevation.htm "Elevation Property (KGIllumination - Keigan Grid)"){#h384982_2
.jumptemplate target="_self"}, and
[SourceMap](sourcemap_kg_operationlibs_kgillumination_p.htm "SourceMap Property (KGIllumination - Keigan Grid)"){#h384983
.jumptemplate target="_self"}, properties must be defined.

## Properties {#p35266114 .heading2 fragmentid="900"}

- [[Azimuth](azimuth_kg_operationlibs_kgillumination_p.htm "Azimuth Property (KGIllumination - Keigan Grid)"){#h384981_3
  .jumptemplate target="_self"}]{#p35266115}
- [[Elevation](elevation.htm "Elevation Property (KGIllumination - Keigan Grid)"){#h384982_3
  .jumptemplate target="_self"}]{#p35266116}
- [[ProgressIndicator](progressindicator_kg_operationlibs_kgillumination_p.htm "ProgressIndicator Property (KGIllumination - Keigan Grid)"){#h384984
  .jumptemplate target="_self"}]{#p35266117}
- [[ResultMap](resultmap_kg_operationlibs_kgillumination_p.htm "ResultMap Property (KGIllumination - Keigan Grid)"){#h384985
  .jumptemplate target="_self"}]{#p35266118}
- [[SourceMap](sourcemap_kg_operationlibs_kgillumination_p.htm "SourceMap Property (KGIllumination - Keigan Grid)"){#h384983_2
  .jumptemplate target="_self"}]{#p35266119}

The properties of the KGIllumination object provide the following
information and controls:

- [Specify the azimuth of the angle of illumination.]{#p35266121}
- [Specify the elevation of the angle of illumination.]{#p35266122}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35266123}
- [Define the output map.]{#p35266124}
- [Specify the input map.]{#p35266125}

## Methods {#p35266126 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_kgillumination_m.htm "Execute Method (KGIllumination - Keigan Grid)"){#h384986
  .jumptemplate target="_self"}]{#p35266127}

The Execute method results in a new map created according to the
properties of the KGIllumination object.

## Remarks {#p35266129 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35266130 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFIncrementalArea object.

This form is an example interface for the object:

![](384979.gif){#f384979 .embeddedgiffiletemplate height="169"
width="451" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_kgillumination_m.htm "Execute Method (KGIllumination - Keigan Grid)"){#h384986_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35266135 .preformatted-small fragmentid="1366507"}
m_MapLayers is a MFRasterLayers object holding a collection 
```

``` {#p35266136 .preformatted-small fragmentid="1366508"}
' of map layers
```

``` {#p35266137 .preformatted-small fragmentid="120030"}
'
```

``` {#p35266138 .preformatted-small fragmentid="1366509"}
' cboSurfaceMap is a combo box populated with map names from
```

``` {#p35266139 .preformatted-small fragmentid="1366510"}
' the m_MapLayers object
```

``` {#p35266140 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35266141 .preformatted-small fragmentid="1"}
```

``` {#p35266142 .preformatted-small fragmentid="1366512"}
Private Sub cmdExecute_Click()
```

``` {#p35266143 .preformatted-small fragmentid="1"}
```

``` {#p35266144 .preformatted-small fragmentid="425442"}
    On Error GoTo ErrorHandler
```

``` {#p35266145 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266146 .preformatted-small fragmentid="1366549"}
    Dim opIllumination As KGIllumination
```

``` {#p35266147 .preformatted-small fragmentid="1366550"}
    Set opIllumination = New KGIllumination
```

``` {#p35266148 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266149 .preformatted-small fragmentid="1366515"}
    'set the map property for the operation
```

``` {#p35266150 .preformatted-small fragmentid="1366551"}
    Set opIllumination.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35266151 .preformatted-small fragmentid="17158"}
        
```

``` {#p35266152 .preformatted-small fragmentid="1366552"}
    'set Azimuth property
```

``` {#p35266153 .preformatted-small fragmentid="1366553"}
    opIllumination.Azimuth = Val(txtAzimuth.Text)
```

``` {#p35266154 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266155 .preformatted-small fragmentid="1366554"}
    'set Elevation property
```

``` {#p35266156 .preformatted-small fragmentid="1366555"}
    opIllumination.Elevation = Val(txtElevation.Text)
```

``` {#p35266157 .preformatted-small fragmentid="17158"}
        
```

``` {#p35266158 .preformatted-small fragmentid="1366556"}
    'set progress indicator object to us
```

``` {#p35266159 .preformatted-small fragmentid="1366557"}
    Set opIllumination.ProgressIndicator = Me
```

``` {#p35266160 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266161 .preformatted-small fragmentid="1366558"}
    'set cursor and status label
```

``` {#p35266162 .preformatted-small fragmentid="1366526"}
    Me.MousePointer = vbArrowHourglass
```

``` {#p35266163 .preformatted-small fragmentid="1366527"}
    m_ProgLabel.Caption = c_StatusLabel
```

``` {#p35266164 .preformatted-small fragmentid="1366528"}
    DoEvents
```

``` {#p35266165 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266166 .preformatted-small fragmentid="1366559"}
    'Execute Operation
```

``` {#p35266167 .preformatted-small fragmentid="1366560"}
    opIllumination.Execute
```

``` {#p35266168 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266169 .preformatted-small fragmentid="1366561"}
    ' if there was a cancel - exit
```

``` {#p35266170 .preformatted-small fragmentid="1366532"}
    If bIsCancel Then GoTo NormalExit
```

``` {#p35266171 .preformatted-small fragmentid="1366533"}
    Me.MousePointer = vbDefault
```

``` {#p35266172 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266173 .preformatted-small fragmentid="1366562"}
    ' if successful - colour the map and set as result
```

``` {#p35266174 .preformatted-small fragmentid="1366563"}
    If Not opIllumination.ResultMap Is Nothing Then
```

``` {#p35266175 .preformatted-small fragmentid="1366564"}
        ColourMap opIllumination.ResultMap
```

``` {#p35266176 .preformatted-small fragmentid="1366565"}
        Set m_Result = opIllumination.ResultMap
```

``` {#p35266177 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35266178 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266179 .preformatted-small fragmentid="1366537"}
NormalExit:
```

``` {#p35266180 .preformatted-small fragmentid="1366566"}
    Set opIllumination = Nothing
```

``` {#p35266181 .preformatted-small fragmentid="1366539"}
    Unload Me
```

``` {#p35266182 .preformatted-small fragmentid="425516"}
    Exit Sub
```

``` {#p35266183 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266184 .preformatted-small fragmentid="425517"}
ErrorHandler:
```

``` {#p35266185 .preformatted-small fragmentid="1366540"}
    MsgBox "Errors Occurred: " & Err.Description
```

``` {#p35266186 .preformatted-small fragmentid="1366541"}
    Resume NormalExit
```

``` {#p35266187 .preformatted-small fragmentid="12742"}
    
```

``` {#p35266188 .preformatted-small fragmentid="73224"}
End Sub
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
