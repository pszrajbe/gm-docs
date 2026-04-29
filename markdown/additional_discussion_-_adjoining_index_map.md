#### Additional Discussion - Adjoining Index Map {#t121229 .heading4}

As previously discussed, an Adjoining Index map portrays an index
feature and the adjoining features that surround it. It is similar to a
Locator Index map in that it portrays the relationship between the Base
map and an index feature. But in addition to defining this relationship,
you are able to establish the distance to consider for the surrounding
adjoining features, which is used to determine the final map extent. The
index feature can be the same as the Base map feature. In this scenario,
the Adjoining Index map might be used to portray the Base map's
surrounding features. An Adjoining Sheets Diagram is a good example of
this, as in the example below.

![](o121226.png){#f121226 .hgdalloutputslinkedgeomediatemplate
height="285" width="218" vspace="0" hspace="0" align="bottom"
border="0"}

Or, the index feature can overlap or completely contain the Base map
feature. In this scenario, the Adjoining Index map might be used to
portray the county feature that contains the Base map and the
surrounding counties, as in the example below.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} There are no counties portrayed in
the top of the index because there is no data.

![](o121230.png){#f121230 .hgdalloutputslinkedgeomediatemplate
height="202" width="223" vspace="0" hspace="0" align="bottom"
border="0"}

### Composing the adjoining index map {#composing-the-adjoining-index-map .heading3}

The options for the composition of the Adjoining Index map include the
capability to define the extent, content, and style for the index
feature. During processing the Adjoining Index map will be constructed
based on the map extent and the named legend definitions. The index
feature to display will be determined for each index and added to the
Adjoining Index map. In the examples above, the shaded area represents
the feature containing the Base map and varies according to the
relationship of the Base map extent and the index feature selected.

### Extent of map defined by {#extent-of-map-defined-by .heading3}

This parameter identifies the feature class or query that will be used
to establish the initial map extent (the index feature) of the Adjoining
Index map, providing a pull-down list of all feature classes and queries
originating from area or compound geometry types. The initial map extent
is determined by identifying which index feature contains the centroid
of the Base map. Using the Advanced options, you can further extend the
Adjoining Index map extent. Unlike the Overview map and Locator Index
map, which use the same map extent for each map, the Adjoining Index map
calculates a new map extent for every sheet processed. The map extent is
based on the feature class or query selected and the extent of the
surrounding adjoining features.

### Advanced {#advanced .heading3}

This provides the capability to adjust the map extent by defining a
distance to consider for the adjoining features. The adjusted map extent
is determined by performing a spatial query that looks for surrounding
features that are within a user defined distance from the index feature.
The larger the user- defined distance, the larger the adjusted map
extent will be. A distance of 0 will not produce any adjoining features,
and therefore, no map extent adjustment will occur.

### Content of map defined by (named legend) {#content-of-map-defined-by-named-legend .heading3}

This parameter identifies the content and symbology of the features
portrayed in the Adjoining Index map. The pull-down list displays all of
the named legends stored in the GeoWorkspace that were defined on the
General tab. The named legend represents the 'background' view of the
Adjoining Index map, and should not contain the index feature containing
the Base map. The geometry for the index feature will be calculated
automatically during processing and added temporarily to the Adjoining
Index map's named legend, using the symbology defined by index Style.
The following example illustrates the content in the named legend used
for the Adjoining Sheets Diagram above. Notice that it does not contain
the index feature.

![](o121225.png){#f121225 .hgdalloutputslinkedgeomediatemplate
height="214" width="177" vspace="0" hspace="0" align="bottom"
border="0"}

The plot scale for Adjoining Index maps is fit to frame, which may
produce unpredictable symbology if the **Size remains constant as
display scale changes** settings on the Style definition dialog box are
unchecked. To ensure optimal results, it is advisable to check the
**Size remains constant as display scale changes** setting for all
features in the named legend. These settings can be globally defined on
the **Display Properties** dialog box in the GeoWorkspace. This approach
ensures that output symbology will be based on the fit-to-frame plot
scale and not the Nominal Map Scale.

**Define style of index feature being added to index map**

This parameter identifies the style for the index graphic, as
illustrated by the shaded area in the Adjoining Sheets Diagram above.
Selecting the **Style** button opens the **Style Definition** dialog
box, which allows you to specify the Area boundary and Area fill style
for the index feature being added. As with the features in the named
legend, this style should have the **Size remains constant as display
scale changes** option checked.
