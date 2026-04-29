#### What is a locator index map? {#t121215 .heading4}

The Locator Index map is similar to the Overview map, but instead of
portraying where the Base map is located within the overview, the
Locator Index map portrays the location of a feature that overlaps the
Base map within the index. The Locator Index map provides the option to
portray up to two separate index features. The Locator Index map is
primarily defined by its map extent and map content.

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Map extent                                                                                                                                                                                                                                Map content
  The map extent defines the geographic extent or footprint for the Locator Index map. Similar to the Overview map, the map extent for the Locator Index map is the same for all sheets, using a single definition, as illustrated below.   The map content defines the features to be portrayed on the Locator Index map. This information is stored as a named legend in the GeoWorkspace.  The index graphic (highlighted area) is calculated automatically for each map composition and does not need to be included in the named legend, as illustrated below.
  ![](o121216.png){#f121216 .hgdalloutputslinkedgeomediatemplate height="220" width="140" vspace="0" hspace="0" align="bottom" border="0"}                                                                                                  ![](o121217.png){#f121217 .hgdalloutputslinkedgeomediatemplate height="226" width="142" vspace="0" hspace="0" align="bottom" border="0"}
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Locator index map {#locator-index-map .heading3}

The maps below illustrate a Locator Index map produced for two separate
Base maps, showing what counties overlap their respective Base maps
within the state of Alabama (the Locator Index map extent). The detail
for the map, obtained from the named legend, consists of state and
county boundaries. The index graphic (the gray shaded area) represents
the index feature (County) that overlaps the Base map. The index
feature(s) to display is determined automatically during the
composition, producing a different result for each Base map processed.
In the example below on the left, the Base map is entirely contained
within a county, so only that county is displayed. In the example below
on the right, the Base map overlaps multiple counties, so each county
that overlaps the Base map is displayed. During the composition, the
index graphic is added to the named legend using the style definition
specified in Batch Plotting.

  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------
  ![](o121218.png){#f121218 .hgdalloutputslinkedgeomediatemplate height="325" width="204" vspace="0" hspace="0" align="bottom" border="0"}   ![](o121219.png){#f121219 .hgdalloutputslinkedgeomediatemplate height="321" width="201" vspace="0" hspace="0" align="bottom" border="0"}
  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------

For an expanded discussion of Locator Index maps in Batch Plotting,
refer to the topic titled [Additional Discussion - Locator Index
Map.](additional_discussion_-_locator_index_map.htm "Additional Discussion - Locator Index Map"){#h121220
.jumptemplate target="_self"}
