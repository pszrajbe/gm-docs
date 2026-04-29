#### What is an adjoining index map? {#t121223 .heading4}

An Adjoining Index map portrays an index feature and the adjoining
features that surround it. It is similar to a Locator Index map in that
it portrays the relationship between the Base map and an index feature.
But in addition to defining this relationship, you are also able to
establish the distance to consider for the surrounding adjoining
features, which is used to determine the final map extent. The map
content definition identifies the \"background\" features in the
Adjoining Index map before the index feature is added.

+--------------------------------------+--------------------------------------+
| Map extent                           | Map content                          |
+--------------------------------------+--------------------------------------+
| The initial map extent is determined | The map content defines the features |
| by the index feature instance that   | to be portrayed on the Adjoining     |
| contains the centroid of the Base    | Index map. This information is       |
| map, as illustrated by the shaded    | stored as a named legend in the      |
| area below. The final map extent is  | GeoWorkspace.  The index graphic     |
| determined by performing a spatial   | (highlighted area) is calculated     |
| query that looks for surrounding     | automatically for each map           |
| features that are within a user      | composition and does not need to be  |
| defined distance from the index      | included in the named legend, as     |
| feature, as illustrated by the       | illustrated below.                   |
| combined outlined areas below.       |                                      |
| Unlike the Overview map and Locator  |                                      |
| Index map which use the same map     |                                      |
| extent for each map, the Adjoining   |                                      |
| Index map calculates a new map       |                                      |
| extent for every sheet processed.    |                                      |
|                                      |                                      |
|                                      |                                      |
+--------------------------------------+--------------------------------------+
| ![](o121224.png){#f121224            | ![](o121225.png){#f121225            |
| .hgdalloutputslinkedgeomediatemplate | .hgdalloutputslinkedgeomediatemplate |
| height="162" width="135" vspace="0"  | height="214" width="177" vspace="0"  |
| hspace="0" align="bottom"            | hspace="0" align="bottom"            |
| border="0"}                          | border="0"}                          |
+--------------------------------------+--------------------------------------+

### Adjoining index maps {#adjoining-index-maps .heading3}

The maps below illustrate Adjoining Index maps produced using two
separate index feature definitions for the same Base map. In the example
on the left, the index feature is the same as the Base map (extent)
feature, which produces an Adjoining Sheets Diagram. In the example on
the right, the index feature is \"County\", which produces an Adjoining
Counties Diagram. There are no adjoining counties to the north, because
there is no data. In both cases, the index feature to display is
determined automatically during the composition by identifying which
index feature instance contains the centroid of the Base map. The detail
for the maps is obtained from their respective named legends. The index
graphic (the green shaded area) represents the index feature, and it is
added to the named legend using the style definition specified in Batch
Plotting. In the Adjoining Index maps below, the distance to consider
for determining the final or adjusted map extent was a short distance,
ensuring that only the immediate surrounding features would be used. To
increase the map extent, simply increase the distance value to include a
wider range of surrounding features.

  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------
  ![](o121226.png){#f121226 .hgdalloutputslinkedgeomediatemplate height="285" width="218" vspace="0" hspace="0" align="bottom" border="0"}   ![](o121227.png){#f121227 .hgdalloutputslinkedgeomediatemplate height="243" width="225" vspace="0" hspace="0" align="bottom" border="0"}
  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------

For an expanded discussion of Adjoining Index maps in Batch Plotting,
refer to the topic titled [Additional Discussion - Adjoining Index
Map.](additional_discussion_-_adjoining_index_map.htm "Additional Discussion - Adjoining Index Map"){#h121228
.jumptemplate target="_self"}
