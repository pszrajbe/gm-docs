#### Additional Discussion - Locator Index Map {#t121221 .heading4}

As previously discussed, the Locator Index map is similar to the
Overview map, but instead of portraying where the Base map resides
within the overview, the Locator Index map portrays the location of the
feature(s) that contains the Base map within the index. The Locator
Index provides the option to portray up to two separate index features.
For example, one of the 22 quadrangles processed is the Huntsville Base
map, which is located in Madison County. The following Locator index map
illustrates which county contains the Huntsville quadrangle and portrays
where the county is located within the state of Alabama. In this case it
is a single instance -- Madison County.

![](o121218.png){#f121218 .hgdalloutputslinkedgeomediatemplate
height="325" width="204" vspace="0" hspace="0" align="bottom"
border="0"}

If the Base map extent were to overlap multiple counties, the Locator
Index map would portray each of the counties, as illustrated in the
following example:

![](o121219.png){#f121219 .hgdalloutputslinkedgeomediatemplate
height="321" width="201" vspace="0" hspace="0" align="bottom"
border="0"}

### Composing the overview map {#composing-the-overview-map .heading3}

The options for the composition of the Locator Index map include the
capability to define the extent, content, and style for the two index
features. During processing, the Locator Index map will be constructed
based on the map extent and the named legend definitions. The index
features to display will be determined for each index and added to the
Locator Index map. In the examples above, the shaded area representing
the feature(s) containing the Base map varies according to the
relationship of the Base map extent and the index feature(s) selected.

### Extent of map defined by {#extent-of-map-defined-by .heading3}

This parameter identifies the feature class or query that will be used
to identify the map extent of the Locator Index map, providing a
pull-down list of all feature classes and queries originating from area
or compound geometry types. Similar to the Overview map, the map extent
for the Locator Index map is the same for all sheets, using a single
definition. If the feature class or query selected contains multiple
records, the first record will be used for the map extent. A simple
attribute query can be performed directly from the Batch Plotting user
interface, or for more complex spatial operations, there are assorted
analytical tools that can be used in GeoMedia before running Batch
Plotting. In the example above, the map extent was defined by the State
feature class, which only contained a single instance -- Alabama, as
illustrated below.

![](o121216.png){#f121216 .hgdalloutputslinkedgeomediatemplate
height="220" width="140" vspace="0" hspace="0" align="bottom"
border="0"}

### Filter {#filter .heading3}

This option opens the standard **Filter** dialog box, enabling you to
create a temporary attribute query that represents a subset of the
feature class defined in the **Map extent defined by** field.

### Content of map defined by (named legend) {#content-of-map-defined-by-named-legend .heading3}

This parameter identifies the content and symbology of the features
portrayed in the Locator Index map. The pull-down list displays all of
the named legends stored in the GeoWorkspace that were defined on the
**General** tab. The named legend represents the 'background' view of
the Locator Index map, and should not contain the index features
containing the Base map. The geometry for the index features will be
calculated automatically during processing and added temporarily to the
Locator Index map's named legend, using the symbology defined by each
index feature Style. The following example illustrates the content in
the named legend used for the County Locator map above. Notice that it
does not contain the index features.

![](o121217.png){#f121217 .hgdalloutputslinkedgeomediatemplate
height="226" width="142" vspace="0" hspace="0" align="bottom"
border="0"}

The plot scale for Locator Index maps is fit-to-frame, which may produce
unpredictable symbology if the **Size remains constant as display scale
changes** settings on the **Style Definition** dialog box are
**unchecked**. To ensure optimal results, it is advisable to check the
**Size remains constant as display scale changes** setting for all
features in the named legend. These settings can be globally defined on
the **Display Properties** dialog box in the GeoWorkspace. This approach
ensures that output symbology will be based on the fit-to-frame plot
scale and not the Nominal Map Scale.

### Generate index feature that contains the base map from {#generate-index-feature-that-contains-the-base-map-from .heading3}

This parameter identifies the first feature to index. During processing,
a temporary spatial query is performed that identifies which index
features 'overlap' the Base map extent. In the County Locator example
above, the index feature identified was the County feature class,
resulting in a Locator Index map that portrays the County instances that
'overlap' the Base map. While the named legend contained the County
feature class (illustrated as outlines without fill), the index feature
(illustrated by the shaded area) portrays only those counties that
overlap the Base map.

### Generate another index feature from {#generate-another-index-feature-from .heading3}

This parameter identifies the second feature to index. During
processing, another temporary spatial query is performed that identifies
which index features 'overlap' the Base map extent. If two features are
being indexed and are being portrayed as shaded areas, it is recommended
that the larger of the two features be defined as the second index
feature. This is due to the temporary addition of the index features to
the named legend. The second index feature is always placed on the
bottom. So if the first index feature has a larger geographic extent, it
is possible that the second index feature could be overprinted by the
first index feature.

### Style {#style .heading3}

These parameters identify the style for the index features, as
illustrated by the shaded area in the County Locator map above.
Selecting the Style button opens the Style definition dialog box, which
allows you to specify the Area boundary and Area fill style for the
index feature(s) being added. As with the features in the named legend,
this style should have the Size remains constant as display scale
changes option checked.
