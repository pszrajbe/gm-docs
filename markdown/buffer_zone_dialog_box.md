## Buffer Zone Dialog Box {#t131735 .heading2}

Selecting **Analysis \> Buffer Zone** opens the **Buffer Zone** dialog
box.

### Dialog Box Options {#dialog-box-options .heading3}

**Buffer zone around**

Allows you to select the [feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
or the [query](javascript:toggleInline('130884') "query"){#h130884
.expandinginlinetemplate target="_self"}[ To request information from a
database; also the request itself. You run queries on feature classes
and on other queries. You can define both attribute filter and spatial
queries. Labels and joins can also be stored as queries.]{#d130884
.expandinginline style="display:none"} to be used to create the [buffer
zones](javascript:toggleInline('131736') "buffer zone"){#h131736
.expandinginlinetemplate target="_self"}[ A designated area around or
within a feature or features on which you can perform spatial
analysis.]{#d131736 .expandinginline style="display:none"} .

**Distance**

**Constant**

Select to enter a constant distance value and unit of measure.  The
default setting for the unit of measure is taken from the setting on the
**Distance** option on the **Units and Formats ([Units and Formats Tab
in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace**
**Coordinate System** dialog box.

**Variable**

Select to choose an attribute that contains distance values that may
vary on a per-feature basis.  The default setting for the unit of
measure is taken from the setting on the **Distance** option on the
**Units and Formats ([Units and Formats Tab in GeoMedia Professional and
GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833_2
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833_2
.jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
System** dialog box.

**Linear endcap type**

Select one of these options to specify the type of endcaps to be placed
around the ends of linear features.  These options are enabled only when
a linear or compound input feature class or query has been selected.

**Rounded**

Specifies that round endcaps be placed at the ends of linear features.
 (The default is rounded.)

**Squared**

Specifies that square endcaps be placed around the ends of linear
features.

**Merge options**

**Merge touching buffer zones**

Select to merge the resulting buffer zones so that overlapping sets of
buffer zone features are merged, but discontiguous buffer zones from a
single input feature retain their grouping.  This option is not selected
by default (the default is that the buffer zones be unmerged).

**Output buffer zones as query**

**Query name**

Accept the default query name, or enter a new name.

**Description**

Enter a description for the new query, or edit an existing description.
 (Optional)

**Display buffer zones in map window**

Select to display the results in a map window.

**Map window name**

Accept the existing map window, or enter a new map window name.

**Style**

Allows you to open the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box so you can specify the area
boundary and fill style for the display of the new buffer-zone feature
class.

**Display buffer zones in data window**

Select to display the results in a data window.

**Data window name**

Accept the existing data window, or enter a new data window name.
