### MFProfile Object (Keigan Grid) {#t382315 .heading3}

The MFProfile object takes as input a map of surface elevations and
creates an output map in which the values represent the cross-sectional
profile of the surface.

Profiles are determined by comparing the elevation of each cell with the
elevations of the two cells on either side of it. The possible
cross-sectional shapes and the values representing them are:

![](385577.gif){#f385577 .embeddedgiffiletemplate height="52"
width="330" vspace="0" hspace="0" align="bottom" border="0"}

When the Skyward property is \"True,\" the output values are degrees
measuring the skyward angle of the profile, for example:

![](385578.gif){#f385578 .embeddedgiffiletemplate height="51"
width="246" vspace="0" hspace="0" align="bottom" border="0"}

In order to execute the Profile operation, the
[Direction](direction.htm "Direction Property (MFProfile - Keigan Grid)"){#h385581
.jumptemplate target="_self"},
[MinimumDistance](minimumdistance.htm "MinimumDistance Property (MFProfile - Keigan Grid)"){#h385582
.jumptemplate target="_self"},
[Skyward](skyward.htm "Skyward Property (MFProfile - Keigan Grid)"){#h385583
.jumptemplate target="_self"}, and
[SourceMap](sourcemap_kg_operationlibs_mfprofileobject_p.htm "SourceMap Property (MFProfile - Keigan Grid)"){#h385584
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35334203 .heading2 fragmentid="900"}

- [[Direction](direction.htm "Direction Property (MFProfile - Keigan Grid)"){#h385581_2
  .jumptemplate target="_self"}]{#p35334204}
- [[MinimumDistance](minimumdistance.htm "MinimumDistance Property (MFProfile - Keigan Grid)"){#h385582_2
  .jumptemplate target="_self"}]{#p35334205}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfprofileobject_p.htm "ProgressIndicator Property (MFProfile - Keigan Grid)"){#h385585
  .jumptemplate target="_self"}]{#p35334206}
- [[ResultMap](resultmap_kg_operationlibs_mfprofileobject_p.htm "ResultMap Property (MFProfile - Keigan Grid)"){#h385586
  .jumptemplate target="_self"}]{#p35334207}
- [[Skyward](skyward.htm "Skyward Property (MFProfile - Keigan Grid)"){#h385583_2
  .jumptemplate target="_self"}]{#p35334208}
- [[SourceMap](sourcemap_kg_operationlibs_mfprofileobject_p.htm "SourceMap Property (MFProfile - Keigan Grid)"){#h385584_2
  .jumptemplate target="_self"}]{#p35334209}

The properties of the MFProfile object provide the following information
and controls:

- [Define the viewing direction of the profile]{#p35334211}
- [Specify the minimum vertical distance difference between a cell and
  its neighbors that is considered \"non-flat.\".]{#p35334212}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35334213}
- [Identify the results map.]{#p35334214}
- [Specify that the output values are the skyward angle of the
  profile.]{#p35334215}
- [Identify the input map of surface elevation data.]{#p35334216}

## Methods {#p35334217 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfprofileobject_m.htm "Execute Method (MFProfile - Keigan Grid)"){#h385587
  .jumptemplate target="_self"}]{#p35334218}

The Execute method results in a new map created according to the
properties of the MFProfile object.

## Remarks {#p35334220 .heading2 fragmentid="146480"}

The Profile operation can be used to create ridge and channel maps that
can help identify summits and ridge and swale terrain. They can also be
used to predict paths of movement either by animals, humans, or fluids.

## Sample Form Layout and Code {#p35334222 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample MFcontainer project. The MFcontainer project is provided in the
distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFProfile object.

This form is an example interface for the object:

![](385579.gif){#f385579 .embeddedgiffiletemplate height="243"
width="461" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfprofileobject_m.htm "Execute Method (MFProfile - Keigan Grid)"){#h385587_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35334227 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35334228 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35334229 .preformatted-small fragmentid="1369121"}
'cboDirection is a combo box populated with cardinal compass directions
```

``` {#p35334230 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35334231 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35334232 .preformatted-small fragmentid="1369122"}
Dim opProfile As MFProfile
```

``` {#p35334233 .preformatted-small fragmentid="1369123"}
Set opProfile = New MFProfile
```

``` {#p35334234 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35334235 .preformatted-small fragmentid="1367791"}
'set the map property for the operation
```

``` {#p35334236 .preformatted-small fragmentid="1369124"}
Set opProfile.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35334237 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35334238 .preformatted-small fragmentid="1369125"}
'Check to see which option button was selected
```

``` {#p35334239 .preformatted-small fragmentid="1369126"}
If optSkyward.value = True Then
```

``` {#p35334240 .preformatted-small fragmentid="1369127"}
    opProfile.Skyward = True
```

``` {#p35334241 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35334242 .preformatted-small fragmentid="1369128"}
    opProfile.Skyward = False
```

``` {#p35334243 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35334244 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35334245 .preformatted-small fragmentid="1369129"}
'Set the direction property
```

``` {#p35334246 .preformatted-small fragmentid="1369130"}
If cboDirection.Text = "East" Then
```

``` {#p35334247 .preformatted-small fragmentid="1369131"}
    opProfile.Direction = mfEast
```

``` {#p35334248 .preformatted-small fragmentid="1369132"}
ElseIf cboDirection.Text = "North" Then
```

``` {#p35334249 .preformatted-small fragmentid="1369133"}
    opProfile.Direction = mfNorth
```

``` {#p35334250 .preformatted-small fragmentid="1369134"}
ElseIf cboDirection.Text = "South" Then
```

``` {#p35334251 .preformatted-small fragmentid="1369135"}
    opProfile.Direction = mfSouth
```

``` {#p35334252 .preformatted-small fragmentid="1369136"}
ElseIf cboDirection.Text = "West" Then
```

``` {#p35334253 .preformatted-small fragmentid="1369137"}
    opProfile.Direction = mfWest
```

``` {#p35334254 .preformatted-small fragmentid="1369138"}
ElseIf cboDirection.Text = "Northwest" Then
```

``` {#p35334255 .preformatted-small fragmentid="1369139"}
    opProfile.Direction = mfNorthWest
```

``` {#p35334256 .preformatted-small fragmentid="1369140"}
ElseIf cboDirection.Text = "Northeast" Then
```

``` {#p35334257 .preformatted-small fragmentid="1369141"}
    opProfile.Direction = mfNorthEast
```

``` {#p35334258 .preformatted-small fragmentid="1369142"}
ElseIf cboDirection.Text = "Southwest" Then
```

``` {#p35334259 .preformatted-small fragmentid="1369143"}
    opProfile.Direction = mfSouthWest
```

``` {#p35334260 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35334261 .preformatted-small fragmentid="1369144"}
    opProfile.Direction = mfSouthEast
```

``` {#p35334262 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35334263 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35334264 .preformatted-small fragmentid="1369145"}
'Set the magnitude of the minimum change
```

``` {#p35334265 .preformatted-small fragmentid="1368307"}
Dim objDist As MFDistance
```

``` {#p35334266 .preformatted-small fragmentid="1369146"}
Set objDist = New MFDistance
```

``` {#p35334267 .preformatted-small fragmentid="1369147"}
objDist.Magnitude = CDbl(txtMinChange.Text)
```

``` {#p35334268 .preformatted-small fragmentid="1369148"}
'Find out which resolution units were picked
```

``` {#p35334269 .preformatted-small fragmentid="1369149"}
If cboUnits.Text = "Inches" Then
```

``` {#p35334270 .preformatted-small fragmentid="1369150"}
    objDist.units = mfInches
```

``` {#p35334271 .preformatted-small fragmentid="1369151"}
ElseIf cboUnits.Text = "Feet" Then
```

``` {#p35334272 .preformatted-small fragmentid="1369152"}
    objDist.units = mfFeet
```

``` {#p35334273 .preformatted-small fragmentid="1369153"}
ElseIf cboUnits.Text = "Miles" Then
```

``` {#p35334274 .preformatted-small fragmentid="1369154"}
    objDist.units = mfMiles
```

``` {#p35334275 .preformatted-small fragmentid="1369155"}
ElseIf cboUnits.Text = "Millimeters" Then
```

``` {#p35334276 .preformatted-small fragmentid="1369156"}
    objDist.units = mfMillimeters
```

``` {#p35334277 .preformatted-small fragmentid="1369157"}
ElseIf cboUnits.Text = "Centimeters" Then
```

``` {#p35334278 .preformatted-small fragmentid="1369158"}
    objDist.units = mfCentimeters
```

``` {#p35334279 .preformatted-small fragmentid="1369159"}
ElseIf cboUnits.Text = "Meters" Then
```

``` {#p35334280 .preformatted-small fragmentid="1369160"}
    objDist.units = mfMeters
```

``` {#p35334281 .preformatted-small fragmentid="1369161"}
ElseIf cboUnits.Text = "Kilometers" Then
```

``` {#p35334282 .preformatted-small fragmentid="1369162"}
    objDist.units = mfKilometers
```

``` {#p35334283 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35334284 .preformatted-small fragmentid="1369163"}
    objDist.units = mfNone
```

``` {#p35334285 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35334286 .preformatted-small fragmentid="1369164"}
Set opProfile.MinimumDistance = objDist
```

``` {#p35334287 .preformatted-small fragmentid="1369165"}
Set objDist = Nothing
```

``` {#p35334288 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35334289 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35334290 .preformatted-small fragmentid="1369166"}
opProfile.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
