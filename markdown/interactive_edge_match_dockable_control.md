##### Interactive Edge Match Dockable Control {#t341692 .heading5}

This dockable control opens when you select **Toolbox \> Edge Match \>
Interactive**.  Use it to set parameters that control the point where
the features merge.

![](o342071.png){#f342071 .hgdalloutputslinkedgeomediatemplate
height="44" width="578" vspace="0" hspace="0" align="bottom" border="0"}

### Dockable Control Options {#dockable-control-options .heading3}

**Weight 1**

Determines the amount of influence the first selected feature has in
determining the merge point of the two features.  When you enter a
number, the **Weight 2** percentage is calculated so that the two
weights total 100%.

**Weight 2**

Determines the amount of influence the second selected feature has in
determining the merge point of the two features.  When you enter a
number, the **Weight 1** percentage is calculated so that the two
weights total 100%.

**Adjustment distance**

Enter a distance that determines how far back on the selected features
the editing starts.  The units displayed for this field are set in
GeoMedia Professional on the **GeoWorkspace Coordinate System** dialog
 box **Units and Formats** tab.

**Use Edge Match Boundary Line**

You can use this option if you have previously used [Set Edge Match
Boundary
Line](SetEdgeMatchBoundaryLine.htm "Set Edge Match Boundary Line"){#h342077
.jumptemplate target="_self"}.  This option uses the feature selected in
Set Edge Match Boundary Line to determine the merge point of the two
features, instead of using the Weight 1 and Weight 2 values.
