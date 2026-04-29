#### Additional Discussion - Base Map {#t121199 .heading4}

Looking at the contents of a mapping layout sheet, one notices a
collection of maps and marginalia assembled to provide a visual
representation of a particular geographic phenomenon. The maps contain
the desired geographic features, while the marginalia provides
additional information necessary to assist in map reading and
navigation. The Composition workflow in Batch Plotting provides an
assortment of options to assist the map producer in designing the map.
There are up to four different types of maps that can be placed: a Base
map, an Overview map, an Adjoining Index map, and a Locator Index map --
each providing a unique set of parameters for customizing the final
product. In addition, there is an assortment of marginalia options
available for placing a cartographic grid, legend, scale bar, and north
arrow. The degree of customization and marginalia placement varies based
on the type of map being placed in the layout sheet.

The Base map is the primary map on the layout sheet, providing the focus
upon which all of the rest of the map types and marginalia is based on.
The Base map generally provides more geographic detail in its content
than the other map types and is typically the largest map on the layout
sheet. Overview and Index maps illustrate the relationship of the Base
map to a larger or adjoining geographical area and are generally shown
as overview images in small frames with less detail. While there may be
multiple maps on the layout sheet, the marginalia items are typically
associated with the Base map, rather than the other map types. In the
example below there are two maps, a Base map and an Overview map. The
Base map is the larger of the two and contains more detail. The Overview
map portrays where the Base map occurs within the county. In terms of
the marginalia, the legend, north arrow, scale bar, map scale,
cartographic grid, projection information, and map title all refer to
the Base map.

![](o121200.png){#f121200 .hgdalloutputslinkedgeomediatemplate
height="256" width="337" vspace="0" hspace="0" align="bottom"
border="0"}

A majority of the overall map design of the layout sheet occurs when
designing the layout template. It is at this point where the map frames
are positioned in the layout sheet and where the associated Base map
marginalia frames are placed using the **Insert Layout Frames** command.
In addition, [variable text
strings](variable_text_string_substitution.htm "Variable Text String Substitution"){#h121201
.jumptemplate target="_self"} can be placed in the layout template.
During processing, all of the variable text strings are automatically
substituted with the appropriate information obtained from System,
GeoWorkspace, or Warehouse sources. The Warehouse variables are
determined by the attributes available on the Base map's map extent
definition, enabling you to substitute attribute values associated with
the Base map definition during processing. For example, if the map
extent feature class has an attribute called 'Name', the value of this
attribute can be substituted from '\[Name\]' in the layout template to
'attribute value' in the completed composition. This can be beneficial
for automatically assigning map titles or other information specifically
associated with a given Base map occurrence. The remainder of the map
design takes place during the composition phase in Batch Plotting.

### Composing the base map {#composing-the-base-map .heading3}

The Base map parameters are composed of map and naming options. The map
options provide the capability to define the extent, content, and scale
of the Base map. The naming option is necessary for internal processing
and output file name generation.

#### Extent of map defined by {#extent-of-map-defined-by .heading4}

This parameter identifies the feature class or query that will be used
to identify the map extent of the Base map, providing a pull-down list
of all feature classes and queries originating from area or compound
geometry types. During processing, the shape defining the feature class
or query instance will be used to define the geographic extent or
footprint of each map. For every instance found in the record set, a
layout sheet will be composed, producing a unique map extent for each
Base map (assuming of course that each instance has a unique geometry
and geographic location). Map extent features can be orthogonal or
irregular. The process of using a feature class or query for the map
extent and placing it into a layout frame defined in the template is the
same process as inserting a map into the layout sheet interactively
using the Existing Shape method with the **Insert Graphics into Layout
Frames** command. It is often desirable to process a subset of features
when composing layout sheets, and this is easily accomplished using any
of the available attribute or spatial analytical tools. A simple
attribute query can be performed directly from the Batch Plotting user
interface. For more complex spatial operations, a Spatial Query, Spatial
Intersection, or Spatial Difference can be performed in GeoMedia before
running Batch Plotting. The example below portrays all 911 of the 7.5
minute quadrangles located in the state of Alabama. Using a Spatial
Query, a subset of quadrangles can be generated that contains only those
quadrangles that 'touch' Madison County. The result is portrayed with a
red outline and pink fill. This reduces the number of quadrangles
processed from 911 down to 22.  

![](o121203.png){#f121203 .hgdalloutputslinkedgeomediatemplate
height="449" width="288" vspace="0" hspace="0" align="bottom"
border="0"}

#### Filter {#filter .heading4}

This option opens the standard **Filter** dialog box, enabling you to
create a temporary attribute query that reduces the amount of Base maps
to process in the **Map extent defined by** field.

#### Select attribute to be used for file name or sheet name {#select-attribute-to-be-used-for-file-name-or-sheet-name .heading4}

The output options from a Batch Plotting Composition session can either
be 'Print' using the standard Windows printing interface or 'Export' to
an external disk file. When printing, it is possible to 'Print to file',
where each layout sheet composed will produce a printer file on disk
that can be submitted for plotting at a later date. When exporting, it
is possible to output assorted file formats, each requiring a unique
file name. In the case of a GeoMedia Layout Sheet, a unique sheet name
is required. To accommodate this requirement, an attribute value is used
to produce the unique file name or sheet name. The attributes in the
pull-down list **Select attribute to be used for file name or sheet
name** are obtained from the feature class or query specified in the
**Extent of map defined by** field. This ensures that a different set of
attributes will be evaluated, one for each Base map being processed. It
is, therefore, advisable to select an attribute that contains unique
values, such as the sheet name or sheet number.  

#### Content of map defined by (named legend) {#content-of-map-defined-by-named-legend .heading4}

This parameter identifies the content and symbology of the features
portrayed in the Base map. The pull-down list displays all of the named
legends stored in the GeoWorkspace that were defined on the **General**
tab. When processing multiple sheets, it is desirable to ensure that the
symbology of the features portrayed is consistent from one sheet to the
next. This is easily accomplished when the plot scale is user-defined.
However, when the plot scale is fit to frame, each Base map can be a
different scale. Variable scales can produce different symbology
depending on the **Size remains constant as display scale changes**
setting on the **Style Definition** dialog box. When composing sheets at
a user-defined plot scale, it is advisable to set the **Nominal Map
Scale** in the GeoWorkspace equal to the user-defined plot scale and to
**uncheck** the **Size remains constant as display scale changes**
setting for all features in the named legend. When composing sheets
using fit-to- frame plot scale, it is advisable to check the **Size
remains constant as display scale changes** setting for all features in
the named legend. These settings can be globally defined on the
**Display Properties** dialog box in the GeoWorkspace. This approach
ensures that output symbology will be consistent across sheets,
regardless of plot scale. In terms of the Base map legend produced in
the layout sheet, all of the display settings in the named legend will
be honored, such as Display On / Off, Display by Scale, and Hide Legend
Entry.  

#### Plot scale {#plot-scale .heading4}

This parameter identifies the output plot scale of the Base map,
providing the option to specify **User defined** or **Fit to frame**.
Both options place the center of the Base map relative to the center of
the map frame in the layout template. In the case of the **User
defined** plot scale, the size of the Base map will be determined by the
relationship between the map extent and the defined plot scale. If the
size of the scaled Base map does not match the size of the map frame,
the map frame will be resized to accommodate the user- defined plot
scale, potentially causing the map to overlap other graphics in the
layout template or to even extend off of the layout sheet. To avoid
this, you should construct the map frames in the layout template
relative to the map extent feature class (with the intended plot scale
in mind). For example, if the scale of the base map is 1 inch equal 1
mile (1:63,360), and the map frame in the layout template is 10 inches
by 14 inches, the features defining the map extent in the map window
should be 10 miles by 14 miles. This ensures that when the map extent is
scaled to 1:63,360 and placed in the map frame, it is an exact fit. If
the map extent is irregular and different sizes and you want the base
map on all of the layout sheets to be the same scale, the user-defined
scale should be determined such that the largest map extent will never
exceed the size of the map frame when placed at the specified scale. In
the case of **Fit to frame** plot scale, a "best fit" is performed of
the map extent relative to the map frame in the 'X' or 'Y' direction.
The resulting Base map never exceeds the size of the map frame in the
layout template.

#### Cartographic grid definition {#cartographic-grid-definition .heading4}

This parameter identifies the grid definition file for placing a
cartographic grid. The grid definition file is constructed using the
**Insert Cartographic Grid** command by saving the desired settings
using the **Save As** option. To build a grid definition file, place a
map in the layout window that simulates a desired map produced in a
Batch Plotting composition. Specify the desired settings for the
neatline, grid, ticks and crosses, and the border. It is advisable to
produce a preview of the cartographic grid to ensure the proper results.
When you are satisfied with the grid definition, save the settings as a
GeoMedia Cartographic Grid Definition file. During the Batch Plotting
composition, the neatline extent will be recalculated for the map extent
defined for each Base map.

![](o121204.png){#f121204 .hgdalloutputslinkedgeomediatemplate
height="493" width="302" vspace="0" hspace="0" align="bottom"
border="0"}

The example above illustrates a typical layout sheet composed in Batch
Plotting. It represents one of the 22 Madison County quadrangles
referred to earlier and contains a Base map, an Overview map, a Locator
Index map, and an Adjoining Index map. The Overview map shows where the
Huntsville quadrangle resides within Madison County. The County Locator
shows where Madison County resides within the state of Alabama, and the
Adjoining Sheets Diagram shows the names of those quadrangles that
surround the Huntsville quadrangle.
