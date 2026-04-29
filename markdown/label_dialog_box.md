## Insert Label Dialog Box {#t131716 .heading2}

Select **Vector \> Annotation \> Text and Labels \> Insert Text and
Labels \>** **[Insert
Label](defining_a_label.htm "Defining a Label"){#h131717 .jumptemplate
target="_self"}** to open the **Insert** **Label** dialog box. This
dialog box lets you define the content and layout of a label.

### Dialog Box Options {#dialog-box-options .heading3}

**Label features in**

Specify the feature class or query containing features to be labeled
from the list of all categories, reference features, queries, and
connections available in the GeoWorkspace.

**Content**

**Attributes**

Lists the attributes associated with the selected feature class or
query.

**Layout**

Specifies the text and attributes used to create the content of the
labels, and allows you to place new lines to format the appearance of
the label. To place a new line, press CTRL+ENTER.

**Placement**

**Orientation**

Specify the orientation for the labels. The available orientations are
**Place at angle** and **Orient to geometry**. **Place at angle** is the
default orientation mode. For **Orient to geometry**, snapping to a
geometry places the label rotated to the direction of the geometry
snapped to.

**Deg**

Specify the appropriate label rotation angle. The valid range is -360 to
360 degrees, and the default is 0. The angle unit and precision setting
are based on the default settings defined on the **Units and Formats
([Units and Formats Tab in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace**
**Coordinate System** dialog box.

**Alignment**

Specifies the alignment for labels. The alignment specifies one of nine
available positions around the calculated origin of the label. Each
position describes where the midpoint of the feature is in relation to
the label.

**Offset horizontally by**

Specifies the horizontal offset. This offset specifies the horizontal
distance the label is placed from the calculated origin of the label.

**Offset vertically by**

Specifies the vertical offset. This offset specifies the vertical
distance the label is placed from the calculated origin of the label.

**Place single label along contiguous linear features**

Select to specify that duplicate labels should not be placed.

**Output labels as**

Specifies the query or feature class in which the label is stored.

**Query** option button

Specifies that the label will be output as a query. Outputting as a
query allows the labels to be automatically associated with the feature
being labeled. Thus, labels automatically update if attribute values on
which they are based change and are moved, deleted, and so forth, when
their corresponding features are edited. However, labels cannot be
edited until output to a read-write feature class.

**Feature class** option button

Specifies that the label will be output to a feature class. Outputting
as a feature class does not provide the active link for attribute
values, but allows the labels to be edited independently of their
corresponding features. It also stores them in the specified warehouse.

**Connection**

Specifies the read-write connection in which you want to store the
label. This warehouse must be opened as a read-write connection. (This
text box appears only when the **Feature Class** output option is
selected.)

**Feature class** text box

Specifies the name of the feature class in which you want to store the
label. Select a name from the drop-down menu, or type a name in the
box. (This text box appears only when the **Feature Class** output
option is selected.)

**Query name**

Specifies the name of the query in which to store the labels. (This text
box appears only when the **Query** output option is selected.)

**Description**

An optional description for the label.

**Enable leader lines**

Select to set up the leader line feature class and leader terminator
query.

**Display labels in map window**

**Map window name**

Specifies the map window in which the labels are displayed. Accept the
default name, enter a new name, or use the drop-down list to select
another map window.

**Style**

Use the default text style in which to display the labels in the map
window; or, to change the style, click **Style** to access the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box.
