### MFSuperSpread Object (Keigan Grid) {#t382532 .heading3}

The MFSuperSpread object creates an output map in which the cell values
are distances, costs, or define network paths from locations specified
by the input map. The calculation of distances, costs, or paths can take
elevations into account, be restricted to uphill or downhill paths, or
be limited to a network.

## Properties {#p35365252 .heading2 fragmentid="900"}

- [[Cost](cost_kg_operationlibs_mfsuperspreadobject_p.htm "Cost Property (MFSuperSpread - Keigan Grid)"){#h385897
  .jumptemplate target="_self"}]{#p35365253}
- [[IntoNetworkMap](intonetworkmap_kg_operationlibs_mfsuperspreadobject_p.htm "IntoNetworkMap Property (MFSuperSpread - Keigan Grid)"){#h385898
  .jumptemplate target="_self"}]{#p35365254}
- [[MaximumDistance](maximumdistance_kg_operationlibs_mfsuperspreadobject_p.htm "MaximumDistance Property (MFSuperSpread - Keigan Grid)"){#h385899
  .jumptemplate target="_self"}]{#p35365255}
- [[OutOfNetworkMap](outofnetworkmap_kg_operationlibs_mfsuperspreadobject_p.htm "OutOfNetworkMap Property (MFSuperSpread - Keigan Grid)"){#h385900
  .jumptemplate target="_self"}]{#p35365256}
- [[OutputDistanceMap](outputdistancemap.htm "OutputDistanceMap Property (MFSuperSpread - Keigan Grid)"){#h385901
  .jumptemplate target="_self"}]{#p35365257}
- [[OutputPathBackMap](outputpathbackmap.htm "OutputPathBackMap Property (MFSuperSpread - Keigan Grid)"){#h385902
  .jumptemplate target="_self"}]{#p35365258}
- [[OutputPathMap](outputpathmap.htm "OutputPathMap Property (MFSuperSpread - Keigan Grid)"){#h385903
  .jumptemplate target="_self"}]{#p35365259}
- [[OutputSourceValueMap](outputsourcevaluemap.htm "OutputSourceValueMap Property (MFSuperSpread - Keigan Grid)"){#h385904
  .jumptemplate target="_self"}]{#p35365260}
- [[Precision](precision_kg_operationlibs_mfsuperspreadobject_p.htm "SuperPrecision Property (MFSuperSpread - Keigan Grid)"){#h385905
  .jumptemplate target="_self"}]{#p35365261}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfsuperspreadobject_p.htm "ProgressIndicator Property (MFSuperSpread - Keigan Grid)"){#h385906
  .jumptemplate target="_self"}]{#p35365262}
- [[SourceMap](sourcemap_kg_operationlibs_mfsuperspreadobject_p.htm "SourceMap Property (MFSuperSpread - Keigan Grid)"){#h385907
  .jumptemplate target="_self"}]{#p35365263}
- [[SpreadRestriction](spreadrestriction_kg_operationlibs_mfsuperspreadobject_p.htm "SpreadRestriction Property (MFSuperSpread - Keigan Grid)"){#h385908
  .jumptemplate target="_self"}]{#p35365264}
- [[SurfaceMap](surfacemap_kg_operationlibs_mfsuperspreadobject_p.htm "SurfaceMap Property (MFSuperSpread - Keigan Grid)"){#h385909
  .jumptemplate target="_self"}]{#p35365265}

The properties of the MFSuperSpread object provide the information and
controls to:

- [Compute the costs associated with distance from specified
  cells.]{#p35365267}
- [Restrict the computation of distances to a defined
  network.]{#p35365268}
- [Specify a maximum limit to the distance calculations.]{#p35365269}
- [Supply elevation data so that the distance calculations include
  changes in vertical distance.]{#p35365270}
- [Restrict computations to either level and uphill distances, or level
  and downhill distances.]{#p35365271}
- [Specify the precision of the cost/distance computations.]{#p35365272}
- [Define the cells from which cost/distance is measured.]{#p35365273}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35365274}

## Methods {#p35365275 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfsuperspreadobject_m.htm "Execute Method (MFSuperSpread - Keigan Grid)"){#h385910
  .jumptemplate target="_self"}]{#p35365276}

The Execute method results in a new map created according to the
properties of the MFSuperSpread object.

## Remarks {#p35365278 .heading2 fragmentid="146480"}

The Spread operation is used to measure distance and length, create
buffers, and determine travel costs and optimal routes.

## Sample Form Layout and Code {#p35365280 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFSpread object.

This form is an example interface for the object

![](385846.gif){#f385846 .embeddedgiffiletemplate height="313"
width="510" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfsuperspreadobject_m.htm "Execute Method (MFSuperSpread - Keigan Grid)"){#h385910_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35365285 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35365286 .preformatted-small fragmentid="1370054"}
'cboTargetList is a combo box populated with map names from the m_MapLayers object
```

``` {#p35365287 .preformatted-small fragmentid="1370055"}
'cboSurfaceList is a combo box populated with map names from the m_MapLayers object
```

``` {#p35365288 .preformatted-small fragmentid="1370056"}
'cboCostMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35365289 .preformatted-small fragmentid="1370057"}
'cboIntoNetwork is a combo box populated with map names from the m_MapLayers object
```

``` {#p35365290 .preformatted-small fragmentid="1370058"}
'cboOutOfNetwork is a combo box populated with map names from the m_MapLayers object
```

``` {#p35365291 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365292 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35365293 .preformatted-small fragmentid="1370059"}
Dim opSpread As MFSpread  
```

``` {#p35365294 .preformatted-small fragmentid="1370060"}
Set opSpread = New MFSpread
```

``` {#p35365295 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365296 .preformatted-small fragmentid="1368295"}
'Get the name of the target map from the combo box
```

``` {#p35365297 .preformatted-small fragmentid="1370061"}
Set opSpread.TargetMap = m_MapLayers.Item(cboTargetList.ListIndex + 1).Map
```

``` {#p35365298 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365299 .preformatted-small fragmentid="1370062"}
'Create a MFDistance object used to set the Maximum distance of the spread
```

``` {#p35365300 .preformatted-small fragmentid="1367349"}
Dim objDistance As MFDistance
```

``` {#p35365301 .preformatted-small fragmentid="1367350"}
Set objDistance = New MFDistance
```

``` {#p35365302 .preformatted-small fragmentid="1370063"}
'Magnitude of the spread, points spread to this distance
```

``` {#p35365303 .preformatted-small fragmentid="1367351"}
objDistance.Magnitude = CDbl(txtDistance.Text) 
```

``` {#p35365304 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365305 .preformatted-small fragmentid="1370064"}
'Select the proper units for the spread
```

``` {#p35365306 .preformatted-small fragmentid="1367353"}
Select Case cboUnits
```

``` {#p35365307 .preformatted-small fragmentid="1367354"}
    Case "Cells"
```

``` {#p35365308 .preformatted-small fragmentid="1367355"}
        objDistance.units = mfNone
```

``` {#p35365309 .preformatted-small fragmentid="1367356"}
    Case "Inches"
```

``` {#p35365310 .preformatted-small fragmentid="1367357"}
        objDistance.units = mfInches
```

``` {#p35365311 .preformatted-small fragmentid="1367358"}
    Case "Feet"
```

``` {#p35365312 .preformatted-small fragmentid="1367359"}
        objDistance.units = mfFeet
```

``` {#p35365313 .preformatted-small fragmentid="1367360"}
    Case "Miles"
```

``` {#p35365314 .preformatted-small fragmentid="1367361"}
        objDistance.units = mfMiles
```

``` {#p35365315 .preformatted-small fragmentid="1367362"}
    Case "Millimeters"
```

``` {#p35365316 .preformatted-small fragmentid="1367363"}
        objDistance.units = mfMillimeters
```

``` {#p35365317 .preformatted-small fragmentid="1367364"}
    Case "Centimeters"
```

``` {#p35365318 .preformatted-small fragmentid="1367365"}
        objDistance.units = mfCentimeters
```

``` {#p35365319 .preformatted-small fragmentid="1367366"}
    Case "Meters"
```

``` {#p35365320 .preformatted-small fragmentid="1367367"}
        objDistance.units = mfMeters
```

``` {#p35365321 .preformatted-small fragmentid="1367368"}
    Case "Kilometers"
```

``` {#p35365322 .preformatted-small fragmentid="1367369"}
        objDistance.units = mfKilometers
```

``` {#p35365323 .preformatted-small fragmentid="1367370"}
    Case Else
```

``` {#p35365324 .preformatted-small fragmentid="1367355"}
        objDistance.units = mfNone
```

``` {#p35365325 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35365326 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365327 .preformatted-small fragmentid="1367371"}
'Set the Maximum distance equal to the previously created MFDistance object
```

``` {#p35365328 .preformatted-small fragmentid="1370065"}
Set opSpread.MaximumDistance = objDistance  
```

``` {#p35365329 .preformatted-small fragmentid="1370066"}
Set objDistance = Nothing 'Cleanup
```

``` {#p35365330 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365331 .preformatted-small fragmentid="1368314"}
'Set the precision based on the number of decimal places the user enters
```

``` {#p35365332 .preformatted-small fragmentid="1368315"}
'in the maximum distance field
```

``` {#p35365333 .preformatted-small fragmentid="1368316"}
Dim strValue As String
```

``` {#p35365334 .preformatted-small fragmentid="1368317"}
Dim intPlaces As Integer
```

``` {#p35365335 .preformatted-small fragmentid="1368318"}
Dim x As Integer
```

``` {#p35365336 .preformatted-small fragmentid="1370067"}
strValue = txtDistance
```

``` {#p35365337 .preformatted-small fragmentid="1370068"}
'get the number of decimal places
```

``` {#p35365338 .preformatted-small fragmentid="1370069"}
intPlaces = Len(strValue) - InStr(1, strValue, ".")  
```

``` {#p35365339 .preformatted-small fragmentid="1368321"}
If intPlaces = 0 Or intPlaces = Len(strValue) Then
```

``` {#p35365340 .preformatted-small fragmentid="1370070"}
    'if there are no decimal places set the precision equal to 1
```

``` {#p35365341 .preformatted-small fragmentid="1370071"}
    strValue = "1"  
```

``` {#p35365342 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35365343 .preformatted-small fragmentid="1368323"}
    strValue = "0."
```

``` {#p35365344 .preformatted-small fragmentid="1368324"}
    For x = 1 To intPlaces - 1
```

``` {#p35365345 .preformatted-small fragmentid="1370072"}
'Add the approprate number of decimal places to the precision
```

``` {#p35365346 .preformatted-small fragmentid="1370073"}
        strValue = strValue & 0  
```

``` {#p35365347 .preformatted-small fragmentid="1368326"}
    Next x
```

``` {#p35365348 .preformatted-small fragmentid="1368327"}
    strValue = strValue & "1"
```

``` {#p35365349 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35365350 .preformatted-small fragmentid="1368328"}
'The precision is set equal to the decimal value created
```

``` {#p35365351 .preformatted-small fragmentid="1370074"}
opSpread.Precision = Val(strValue) 
```

``` {#p35365352 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365353 .preformatted-small fragmentid="1370075"}
'Determine the cost property values
```

``` {#p35365354 .preformatted-small fragmentid="1370076"}
'Cost property is passed a Variant, this can be an integer, double, or a map...
```

``` {#p35365355 .preformatted-small fragmentid="1370077"}
If optCostMap.value = True And Not cboCostMap.ListIndex = 0 Then
```

``` {#p35365356 .preformatted-small fragmentid="1370078"}
    'If the user chose a map then set the cost property equal to the chosen map
```

``` {#p35365357 .preformatted-small fragmentid="1370079"}
    opSpread.Cost = m_MapLayers.Item(cboCostMap.ListIndex).Map
```

``` {#p35365358 .preformatted-small fragmentid="1370080"}
ElseIf optCostValue.value = True Then
```

``` {#p35365359 .preformatted-small fragmentid="1370081"}
    'If the User chose the cost value option then set the value
```

``` {#p35365360 .preformatted-small fragmentid="1370082"}
    opSpread.Cost = Val(txtCostValue)
```

``` {#p35365361 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35365362 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365363 .preformatted-small fragmentid="1370083"}
'If the user selected a surface map then set it equal to map selected
```

``` {#p35365364 .preformatted-small fragmentid="1370084"}
'This map is optional
```

``` {#p35365365 .preformatted-small fragmentid="1370085"}
If Not cboSurfaceList.ListIndex = 0 Then
```

``` {#p35365366 .preformatted-small fragmentid="1370687"}
    Set opSpread.SurfaceMap = m_MapLayers.Item(cboTargetList.ListIndex).Map
```

``` {#p35365367 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35365368 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365369 .preformatted-small fragmentid="1370087"}
'If the user select an IntoNetworkMap then set it
```

``` {#p35365370 .preformatted-small fragmentid="1370084"}
'This map is optional
```

``` {#p35365371 .preformatted-small fragmentid="1370088"}
If Not cboIntoNetwork.ListIndex = 0 Then
```

``` {#p35365372 .preformatted-small fragmentid="1370089"}
    Set opSpread.IntoNetworkMap = m_MapLayers.Item(cboIntoNetwork.ListIndex).Map
```

``` {#p35365373 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35365374 .preformatted-small fragmentid="1370090"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''    
```

``` {#p35365375 .preformatted-small fragmentid="1370091"}
'If the user selected am OutOfNetworkMap then set it
```

``` {#p35365376 .preformatted-small fragmentid="1370084"}
'This map is optional
```

``` {#p35365377 .preformatted-small fragmentid="1370092"}
If Not cboOutOfNetwork.ListIndex = 0 Then
```

``` {#p35365378 .preformatted-small fragmentid="1370093"}
    Set opSpread.OutOfNetworkMap = m_MapLayers.Item(cboOutOfNetwork.ListIndex).Map
```

``` {#p35365379 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35365380 .preformatted-small fragmentid="1370090"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''    
```

``` {#p35365381 .preformatted-small fragmentid="1370094"}
'Set the Spread Restriction property based on user input for the radio button
```

``` {#p35365382 .preformatted-small fragmentid="1370095"}
If optUpHill.value = True Then
```

``` {#p35365383 .preformatted-small fragmentid="1370096"}
    opSpread.SpreadRestriction = mfUpHill
```

``` {#p35365384 .preformatted-small fragmentid="1370097"}
ElseIf optDownHill.value = True Then
```

``` {#p35365385 .preformatted-small fragmentid="1370098"}
    opSpread.SpreadRestriction = mfDownHill
```

``` {#p35365386 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35365387 .preformatted-small fragmentid="1370099"}
    opSpread.SpreadRestriction = mfNoSpread
```

``` {#p35365388 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35365389 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35365390 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35365391 .preformatted-small fragmentid="1370100"}
opSpread.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
