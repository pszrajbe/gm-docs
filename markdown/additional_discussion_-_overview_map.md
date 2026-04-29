#### Additional Discussion - Overview Map {#t121211 .heading4}

As previously discussed, an Overview map is a zoomed-out view used to
illustrate the relationship of a larger geographical area to the smaller
highlighted Base map. For example, the map below shows where the
Huntsville quadrangle resides within Madison County. The detail in the
map consists of state and county boundaries and the quadrangle outlines.
The shaded area represents the map extent of the Huntsville Base map.

![](o121209.png){#f121209 .hgdalloutputslinkedgeomediatemplate
height="354" width="267" vspace="0" hspace="0" align="bottom"
border="0"}

### Composing the overview map {#composing-the-overview-map .heading3}

In terms of complexity, the Overview map is the simplest of all four of
the map types. The options for the composition of the Overview map
include the capability to define the extent, content, and style for the
overview graphic. During processing, the Overview map will be
constructed based on the map extent and the named legend definitions.
The Base map extent will be determined for each overview and will be
added to the Overview map. In the example above, the shaded area
representing the Base map extent will appear in different locations for
each Base map being processed.

### Extent of map defined by {#extent-of-map-defined-by .heading3}

This parameter identifies the feature class or query that will be used
to identify the map extent of the Overview map, providing a pull-down
list of all feature classes and queries originating from area or
compound geometry types. Unlike the map extent for the Base map, which
is different for each sheet processed, the map extent for the Overview
map is the same for all sheets, using a single definition. If the
feature class or query selected contains multiple records, the first
record will be used for the map extent. A simple attribute query can be
performed directly from the Batch Plotting user interface, or for more
complex spatial operations, there are assorted analytical tools that can
be used in GeoMedia before running Batch Plotting. The following example
illustrates the query used to define the map extent for the Huntsville
Overview map above, produced by performing an Analytical Merge of the
relevant quadrangles.

![](o121212.png){#f121212 .hgdalloutputslinkedgeomediatemplate
height="337" width="288" vspace="0" hspace="0" align="bottom"
border="0"}

### Filter {#filter .heading3}

This option opens the standard **Filter** dialog box, enabling you to
create a temporary attribute query that represents a subset of the
feature class defined in the **Map extent defined by** field.

### Content of map defined by (named legend) {#content-of-map-defined-by-named-legend .heading3}

This parameter identifies the content and symbology of the features
portrayed in the Overview map. The pull-down list displays all of the
named legends stored in the GeoWorkspace that were defined on the
**General** tab. The named legend represents the 'background' view of
the Overview map, and should not contain the feature representing the
Base map extent. The geometry for the Base map extent will be calculated
automatically during processing and added temporarily to the Overview
map's named legend, using the symbology defined by the overview
**Style**. The following example illustrates the content in the named
legend used for the Huntsville Overview map above. Notice that it does
not contain the Base map extent.

![](o121213.png){#f121213 .hgdalloutputslinkedgeomediatemplate
height="304" width="288" vspace="0" hspace="0" align="bottom"
border="0"}

The plot scale for Overview maps is fit to frame, which may produce
unpredictable symbology if the **Size remains constant as display scale
changes** settings on the **Style Definition** dialog box are unchecked.
To ensure optimal results, it is advisable to check the **Size remains
constant as display scale changes** setting for all features in the
named legend. These settings can be globally defined on the **Display
Properties** dialog box in the GeoWorkspace. This approach ensures that
output symbology will be based on the fit-to-frame plot scale and not
the Nominal Map Scale.

### Define style of base map feature being added to overview map {#define-style-of-base-map-feature-being-added-to-overview-map .heading3}

This parameter identifies the style for the overview graphic, as
illustrated by the shaded area in the Huntsville Overview map above.
Selecting the **Style** button opens the Style definition dialog box,
which allows you to specify the Area boundary and Area fill style for
the Base map feature being added. As with the features in the named
legend, this style should have the Size remains constant as display
scale changes option checked.
