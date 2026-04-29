# PublishToCanvasService Extended Properties on LegendEntry

The **PublishToCanvasService** object provides three extended properties
that are used by the **PropertySet** of the **LegendEntry** object,
through the **PublishToCanvasService.InputLegend** property.

**Note**: These extended properties are used only by the KML Canvas for
KML Output.

**Property Name**

**Remarks or Information**

KMLPublishAttributes

Set the value to True on a legend entry to publish all feature
attributes. Attributes are taken from the legend entry recordset
attributes. Only the displayable and non-spatial attributes can be
published. There is not a way to limit which attributes are published
using this extended property; it is all (True) or none (missing or set
to False). If the property is not present, or is empty or null, the
value is assumed to be False.

Example Code:

` PView.Legend Legend = (PView.Legend) m_Legend;`\
`PView.LegendEntries LEs = (PView.LegendEntries) Legend.LegendEntries;`\
`PView.LegendEntry oLE = (PView.LegendEntry) LEs[1];`\
`PDBPipe.GMProperty theProp =`\
`(PDBPipe.GMProperty)Server.CreateObject("GeoMedia.GMProperty",System.Type.Missing);`\
\
`theProp.Name = "KMLPublishAttributes";`\
`theProp.Value = true;`\
\
`LE.PropertySet.Append(theProp);`\

KMLFeatureName

A functional-attribute expression to get the placemark names for the KML
placemarks. A KML placemark is similar to a GeoMedia Feature. A
placemark can contain attribute, style, and geometry information. In
Google Earth, a placemark (name) appears as a list item in the Places
panel. A placemark name is assigned according to in the following order:

1.  From the expression set for the KMLFeatureName property on the
    legend entry, OR

2.  From the expression set for the MapWindowToolTip property on the
    legend entry, OR

3.  From the KML Folder name, suffixed by a unique sequence number. A
    Folder is used to arrange other features hierarchically (folders,
    placemarks, network links, or overlays). The Service assigns Folder
    names.

Example Code (please note that KMLFeatureName is case sensitive):

` FunctionalAttribute objFA;`\
`objFA = new FunctionalAttribute();`\
`objFA.Expression = "STATE_NAME";`\
\
`theProp.Name = "KMLFeatureName";`\
`theProp.Value = objFA;`\
\
`LE.PropertySet.Append(theProp);`\

KMLAltitudeMode

A property that allows the KML altitude mode to be changed between
\"Absolute\" or \"clampToGround\"

Example Code(please note that KMLAltitudeMode is case sensitive):

` string altMode = "clampToGround";`\
`theProp.Name = "KMLAltitudeMode";`\
\
`theProp.Value = altMode;`\
\
`LE.PropertySet.Append(theProp);`\
