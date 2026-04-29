#### What is an overview map? {#t121206 .heading4}

An Overview map is a zoomed-out view used to illustrate the relationship
of a larger geographical area to the smaller highlighted Base map. The
Overview map is primarily defined by its map extent and map content.

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Map extent                                                                                                                                                                                                                                                                                                Map content
  The map extent defines the geographic extent or footprint for the Overview map. Unlike the map extent for the Base map, which is different for each sheet processed, the map extent for the Overview map is the same for all sheets, using a single definition as illustrated by the shaded area below.   The map content defines the features to be portrayed on the Overview map. This information is stored as a named legend in the GeoWorkspace.  The overview graphic (highlighted area) is calculated automatically for each map composition and does not need to be included in the named legend, as illustrated below.
  ![](o121207.png){#f121207 .hgdalloutputslinkedgeomediatemplate height="237" width="184" vspace="0" hspace="0" align="bottom" border="0"}                                                                                                                                                                  ![](o121208.png){#f121208 .hgdalloutputslinkedgeomediatemplate height="196" width="189" vspace="0" hspace="0" align="bottom" border="0"}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Overview map {#overview-map .heading3}

The Overview map below shows where the Huntsville quadrangle (the Base
map extent) resides within Madison County (the Overview map extent). The
detail for the map, obtained from the named legend, consists of state
and county boundaries, and the quadrangle outlines. The overview graphic
(the pink shaded area) represents the map extent of the Huntsville Base
map. The position of the overview graphic is calculated automatically
during the composition, producing a different result for each Base map
processed. The overview graphic is added to the named legend using the
style definition specified in Batch Plotting.

![](o121209.png){#f121209 .hgdalloutputslinkedgeomediatemplate
height="354" width="267" vspace="0" hspace="0" align="bottom"
border="0"}

For an expanded discussion of Overview maps in Batch Plotting, refer to
the topic titled [Additional Discussion - Overview
Map](additional_discussion_-_overview_map.htm "Additional Discussion - Overview Map"){#h121210
.jumptemplate target="_self"}.
