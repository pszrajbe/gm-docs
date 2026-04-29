### MFSpread Object (Keigan Grid) {#t382497 .heading3}

The MFSpread object creates a new map in which the cell values are
distance (or cost associated with distance) from specified cells in the
input map. The properties of this object can be defined to specify that
output values are the costs associated with cumulative distance; the
cumulative costs are computed using incremental costs defined either by
a map of costs or as a constant value. Vertical distances associated
with terrain can be specified and used to compute distances. The
direction in which distances are measured can be restricted and a
maximum distance to be computed defined.

In order to execute the Spread operation, the
[Cost](cost_kg_operationlibs_mfspreadobject_p.htm "Cost Property (MFSpread - Keigan Grid)"){#h385848
.jumptemplate target="_self"},
[MaximumDistance](maximumdistance_kg_operationlibs_mfspreadobject_p.htm "MaximumDistance Property (MFSpread - Keigan Grid)"){#h385849
.jumptemplate target="_self"},
[Precision](precision_kg_operationlibs_mfspreadobject_p.htm "Precision Property (MFSpread - Keigan Grid)"){#h385850
.jumptemplate target="_self"},
[SpreadRestriction](spreadrestriction_kg_operationlibs_mfspreadobject_p.htm "SpreadRestriction Property (MFSpread - Keigan Grid)"){#h385851
.jumptemplate target="_self"}, and
[TargetMap](targetmap.htm "TargetMap Property (MFSpread - Keigan Grid)"){#h385852
.jumptemplate target="_self"} properties must be defined. The
[IntoNetwork](intonetworkmap_kg_operationlibs_mfspreadobject_p.htm "IntoNetworkMap Property (MFSpread - Keigan Grid)"){#h385853
.jumptemplate target="_self"},
[OutOfNetwork](outofnetworkmap_kg_operationlibs_mfspreadobject_p.htm "OutOfNetworkMap Property (MFSpread - Keigan Grid)"){#h385854
.jumptemplate target="_self"}, and
[SourceMap](sourcemap_kg_operationlibs_mfspreadobject_p.htm "SourceMap Property (MFSpread - Keigan Grid)"){#h385855
.jumptemplate target="_self"} properties are optional.

## Properties {#p35351994 .heading2 fragmentid="900"}

- [[Cost](cost_kg_operationlibs_mfspreadobject_p.htm "Cost Property (MFSpread - Keigan Grid)"){#h385848_2
  .jumptemplate target="_self"}]{#p35351995}
- [[IntoNetworkMap](intonetworkmap_kg_operationlibs_mfspreadobject_p.htm "IntoNetworkMap Property (MFSpread - Keigan Grid)"){#h385853_2
  .jumptemplate target="_self"}]{#p35351996}
- [[MaximumDistance](maximumdistance_kg_operationlibs_mfspreadobject_p.htm "MaximumDistance Property (MFSpread - Keigan Grid)"){#h385849_2
  .jumptemplate target="_self"}]{#p35351997}
- [[OutOfNetworkMap](outofnetworkmap_kg_operationlibs_mfspreadobject_p.htm "OutOfNetworkMap Property (MFSpread - Keigan Grid)"){#h385854_2
  .jumptemplate target="_self"}]{#p35351998}
- [[Precision](precision_kg_operationlibs_mfspreadobject_p.htm "Precision Property (MFSpread - Keigan Grid)"){#h385850_2
  .jumptemplate target="_self"}]{#p35351999}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfspreadobject_p.htm "ProgressIndicator Property (MFSpread - Keigan Grid)"){#h385856
  .jumptemplate target="_self"}]{#p35352000}
- [[ResultMap](resultmap_kg_operationlibs_mfspreadobject_p.htm "ResultMap Property (MFSpread - Keigan Grid)"){#h385857
  .jumptemplate target="_self"}]{#p35352001}
- [[SpreadRestriction](spreadrestriction_kg_operationlibs_mfspreadobject_p.htm "SpreadRestriction Property (MFSpread - Keigan Grid)"){#h385851_2
  .jumptemplate target="_self"}]{#p35352002}
- [[SourceMap](sourcemap_kg_operationlibs_mfspreadobject_p.htm "SourceMap Property (MFSpread - Keigan Grid)"){#h385855_2
  .jumptemplate target="_self"}]{#p35352003}
- [[TargetMap](targetmap.htm "TargetMap Property (MFSpread - Keigan Grid)"){#h385852_2
  .jumptemplate target="_self"}]{#p35352004}

The properties of the MFSpread object provide the information and
controls to:

- [Compute the costs associated with distance from specified
  cells.]{#p35352006}
- [Restrict the computation of distances to a defined
  network.]{#p35352007}
- [Specify a maximum limit to the distance calculations.]{#p35352008}
- [Supply elevation data so that the distance calculations include
  changes in vertical distance.]{#p35352009}
- [Restrict computations to either level and uphill distances, or level
  and downhill distances.]{#p35352010}
- [Specify the precision of the distance computations.]{#p35352011}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35352012}

## Methods {#p35352013 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfspreadobject_m.htm "Execute Method (MFSpread - Keigan Grid)"){#h385858
  .jumptemplate target="_self"}]{#p35352014}

The Execute method results in a new map created according to the
properties of the MFSpread object.

## Remarks {#p35352016 .heading2 fragmentid="146480"}

The Spread operation is used to measure distance and length, create
buffers, and determine travel costs and optimal routes.

## Sample Form Layout and Code {#p35352018 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFSpread object.

This form is an example interface for the object:

![](385846.gif){#f385846 .embeddedgiffiletemplate height="313"
width="510" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfspreadobject_m.htm "Execute Method (MFSpread - Keigan Grid)"){#h385858_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35352023 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35352024 .preformatted-small fragmentid="1370054"}
'cboTargetList is a combo box populated with map names from the m_MapLayers object
```

``` {#p35352025 .preformatted-small fragmentid="1370055"}
'cboSurfaceList is a combo box populated with map names from the m_MapLayers object
```

``` {#p35352026 .preformatted-small fragmentid="1370056"}
'cboCostMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35352027 .preformatted-small fragmentid="1370057"}
'cboIntoNetwork is a combo box populated with map names from the m_MapLayers object
```

``` {#p35352028 .preformatted-small fragmentid="1370058"}
'cboOutOfNetwork is a combo box populated with map names from the m_MapLayers object
```

``` {#p35352029 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352030 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35352031 .preformatted-small fragmentid="1370059"}
Dim opSpread As MFSpread  
```

``` {#p35352032 .preformatted-small fragmentid="1370060"}
Set opSpread = New MFSpread
```

``` {#p35352033 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352034 .preformatted-small fragmentid="1368295"}
'Get the name of the target map from the combo box
```

``` {#p35352035 .preformatted-small fragmentid="1370061"}
Set opSpread.TargetMap = m_MapLayers.Item(cboTargetList.ListIndex + 1).Map
```

``` {#p35352036 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352037 .preformatted-small fragmentid="1370062"}
'Create a MFDistance object used to set the Maximum distance of the spread
```

``` {#p35352038 .preformatted-small fragmentid="1367349"}
Dim objDistance As MFDistance
```

``` {#p35352039 .preformatted-small fragmentid="1367350"}
Set objDistance = New MFDistance
```

``` {#p35352040 .preformatted-small fragmentid="1370063"}
'Magnitude of the spread, points spread to this distance
```

``` {#p35352041 .preformatted-small fragmentid="1367351"}
objDistance.Magnitude = CDbl(txtDistance.Text) 
```

``` {#p35352042 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352043 .preformatted-small fragmentid="1370064"}
'Select the proper units for the spread
```

``` {#p35352044 .preformatted-small fragmentid="1367353"}
Select Case cboUnits
```

``` {#p35352045 .preformatted-small fragmentid="1367354"}
    Case "Cells"
```

``` {#p35352046 .preformatted-small fragmentid="1367355"}
        objDistance.units = mfNone
```

``` {#p35352047 .preformatted-small fragmentid="1367356"}
    Case "Inches"
```

``` {#p35352048 .preformatted-small fragmentid="1367357"}
        objDistance.units = mfInches
```

``` {#p35352049 .preformatted-small fragmentid="1367358"}
    Case "Feet"
```

``` {#p35352050 .preformatted-small fragmentid="1367359"}
        objDistance.units = mfFeet
```

``` {#p35352051 .preformatted-small fragmentid="1367360"}
    Case "Miles"
```

``` {#p35352052 .preformatted-small fragmentid="1367361"}
        objDistance.units = mfMiles
```

``` {#p35352053 .preformatted-small fragmentid="1367362"}
    Case "Millimeters"
```

``` {#p35352054 .preformatted-small fragmentid="1367363"}
        objDistance.units = mfMillimeters
```

``` {#p35352055 .preformatted-small fragmentid="1367364"}
    Case "Centimeters"
```

``` {#p35352056 .preformatted-small fragmentid="1367365"}
        objDistance.units = mfCentimeters
```

``` {#p35352057 .preformatted-small fragmentid="1367366"}
    Case "Meters"
```

``` {#p35352058 .preformatted-small fragmentid="1367367"}
        objDistance.units = mfMeters
```

``` {#p35352059 .preformatted-small fragmentid="1367368"}
    Case "Kilometers"
```

``` {#p35352060 .preformatted-small fragmentid="1367369"}
        objDistance.units = mfKilometers
```

``` {#p35352061 .preformatted-small fragmentid="1367370"}
    Case Else
```

``` {#p35352062 .preformatted-small fragmentid="1367355"}
        objDistance.units = mfNone
```

``` {#p35352063 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35352064 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352065 .preformatted-small fragmentid="1367371"}
'Set the Maximum distance equal to the previously created MFDistance object
```

``` {#p35352066 .preformatted-small fragmentid="1370065"}
Set opSpread.MaximumDistance = objDistance  
```

``` {#p35352067 .preformatted-small fragmentid="1370066"}
Set objDistance = Nothing 'Cleanup
```

``` {#p35352068 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352069 .preformatted-small fragmentid="1368314"}
'Set the precision based on the number of decimal places the user enters
```

``` {#p35352070 .preformatted-small fragmentid="1368315"}
'in the maximum distance field
```

``` {#p35352071 .preformatted-small fragmentid="1368316"}
Dim strValue As String
```

``` {#p35352072 .preformatted-small fragmentid="1368317"}
Dim intPlaces As Integer
```

``` {#p35352073 .preformatted-small fragmentid="1368318"}
Dim x As Integer
```

``` {#p35352074 .preformatted-small fragmentid="1370067"}
strValue = txtDistance
```

``` {#p35352075 .preformatted-small fragmentid="1370068"}
'get the number of decimal places
```

``` {#p35352076 .preformatted-small fragmentid="1370069"}
intPlaces = Len(strValue) - InStr(1, strValue, ".")  
```

``` {#p35352077 .preformatted-small fragmentid="1368321"}
If intPlaces = 0 Or intPlaces = Len(strValue) Then
```

``` {#p35352078 .preformatted-small fragmentid="1370070"}
    'if there are no decimal places set the precision equal to 1
```

``` {#p35352079 .preformatted-small fragmentid="1370071"}
    strValue = "1"  
```

``` {#p35352080 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35352081 .preformatted-small fragmentid="1368323"}
    strValue = "0."
```

``` {#p35352082 .preformatted-small fragmentid="1368324"}
    For x = 1 To intPlaces - 1
```

``` {#p35352083 .preformatted-small fragmentid="1370072"}
'Add the approprate number of decimal places to the precision
```

``` {#p35352084 .preformatted-small fragmentid="1370073"}
        strValue = strValue & 0  
```

``` {#p35352085 .preformatted-small fragmentid="1368326"}
    Next x
```

``` {#p35352086 .preformatted-small fragmentid="1368327"}
    strValue = strValue & "1"
```

``` {#p35352087 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35352088 .preformatted-small fragmentid="1368328"}
'The precision is set equal to the decimal value created
```

``` {#p35352089 .preformatted-small fragmentid="1370074"}
opSpread.Precision = Val(strValue) 
```

``` {#p35352090 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352091 .preformatted-small fragmentid="1370075"}
'Determine the cost property values
```

``` {#p35352092 .preformatted-small fragmentid="1370076"}
'Cost property is passed a Variant, this can be an integer, double, or a map...
```

``` {#p35352093 .preformatted-small fragmentid="1370077"}
If optCostMap.value = True And Not cboCostMap.ListIndex = 0 Then
```

``` {#p35352094 .preformatted-small fragmentid="1370078"}
    'If the user chose a map then set the cost property equal to the chosen map
```

``` {#p35352095 .preformatted-small fragmentid="1370079"}
    opSpread.Cost = m_MapLayers.Item(cboCostMap.ListIndex).Map
```

``` {#p35352096 .preformatted-small fragmentid="1370080"}
ElseIf optCostValue.value = True Then
```

``` {#p35352097 .preformatted-small fragmentid="1370081"}
    'If the User chose the cost value option then set the value
```

``` {#p35352098 .preformatted-small fragmentid="1370082"}
    opSpread.Cost = Val(txtCostValue)
```

``` {#p35352099 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35352100 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352101 .preformatted-small fragmentid="1370083"}
'If the user selected a surface map then set it equal to map selected
```

``` {#p35352102 .preformatted-small fragmentid="1370084"}
'This map is optional
```

``` {#p35352103 .preformatted-small fragmentid="1370085"}
If Not cboSurfaceList.ListIndex = 0 Then
```

``` {#p35352104 .preformatted-small fragmentid="1370086"}
    Set opSpread.SourceMap = m_MapLayers.Item(cboTargetList.ListIndex).Map
```

``` {#p35352105 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35352106 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352107 .preformatted-small fragmentid="1370087"}
'If the user select an IntoNetworkMap then set it
```

``` {#p35352108 .preformatted-small fragmentid="1370084"}
'This map is optional
```

``` {#p35352109 .preformatted-small fragmentid="1370088"}
If Not cboIntoNetwork.ListIndex = 0 Then
```

``` {#p35352110 .preformatted-small fragmentid="1370089"}
    Set opSpread.IntoNetworkMap = m_MapLayers.Item(cboIntoNetwork.ListIndex).Map
```

``` {#p35352111 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35352112 .preformatted-small fragmentid="1370090"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''    
```

``` {#p35352113 .preformatted-small fragmentid="1370091"}
'If the user selected am OutOfNetworkMap then set it
```

``` {#p35352114 .preformatted-small fragmentid="1370084"}
'This map is optional
```

``` {#p35352115 .preformatted-small fragmentid="1370092"}
If Not cboOutOfNetwork.ListIndex = 0 Then
```

``` {#p35352116 .preformatted-small fragmentid="1370093"}
    Set opSpread.OutOfNetworkMap = m_MapLayers.Item(cboOutOfNetwork.ListIndex).Map
```

``` {#p35352117 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35352118 .preformatted-small fragmentid="1370090"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''    
```

``` {#p35352119 .preformatted-small fragmentid="1370094"}
'Set the Spread Restriction property based on user input for the radio button
```

``` {#p35352120 .preformatted-small fragmentid="1370095"}
If optUpHill.value = True Then
```

``` {#p35352121 .preformatted-small fragmentid="1370096"}
    opSpread.SpreadRestriction = mfUpHill
```

``` {#p35352122 .preformatted-small fragmentid="1370097"}
ElseIf optDownHill.value = True Then
```

``` {#p35352123 .preformatted-small fragmentid="1370098"}
    opSpread.SpreadRestriction = mfDownHill
```

``` {#p35352124 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35352125 .preformatted-small fragmentid="1370099"}
    opSpread.SpreadRestriction = mfNoSpread
```

``` {#p35352126 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35352127 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35352128 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35352129 .preformatted-small fragmentid="1370100"}
opSpread.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
