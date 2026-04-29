## Unique Value Thematic Options {#t130963 .heading2}

Define the look of your [thematic
display](javascript:toggleInline('130964') "thematic display"){#h130964
.expandinginlinetemplate target="_self"}[ Symbolizes geographic features
according to nongraphic attribute data through the use of color and
other user-defined display properties.]{#d130964 .expandinginline
style="display:none"} based on unique values of feature attributes when
**Unique Value Thematic** is the thematic display type selected in the
**[Add Thematic Legend
Entry](add_thematic_entry_dialog_box.htm "Add Thematic Legend Entry Dialog Box"){#h130966
.jumptemplate target="_self"}** dialog.

### Dialog Options {#dialog-options .heading3}

**Thematic classes**

Specify the following inputs that are required to produce the classes
for the unique value thematic.

**Attribute for classification**

Select an attribute to produce the thematic classes from the list of
displayable attribute fields. When an attribute has an alias name
defined, it is displayed instead of the attribute name. The data types
supported are text, memo, byte, short, long, float, currency, and
double.

**Retain existing styles**

Check to retain the existing styles for the matching thematic classes
when the **Classify** button is clicked. The unique values are used to
determine if the new thematic class is equivalent to the older one. If
they are equivalent, the older style is retained; otherwise, the new
style is applied to the thematic class. This checkbox is enabled only
when the grid is populated; default is unchecked.

**Classify**

Click to automatically define the unique value classifications based on
the selected attribute. When selected, the classifications are added to
the top grid with corresponding labels, counts, and styles. If the
selected attribute has a Picklist table defined, the label field is
populated with descriptions from the Picklist table. The data is sorted
by default in ascending order based on the unique values. Once this
button has been clicked, if you update the values in the Value column,
you must click the **Classify** button again to update the rows in the
grid with the changes. Clicking the **Classify** button again resets the
grid to reflect the original unique values.

**Thematic styles**

Specify the styles for the leaf legend entries of the unique value
thematic classes. Any changes made to the parameters in this frame will
automatically update styles according to each thematic classification.

**Base style**

Click to open the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog to define the base style for all
style-related activities. When the base style is edited, the base style
is immediately applied to all thematic classes in the top grid using the
current color and size schemes. It is also set as the style for the
**Other** item in the bottom grid.

**Assign colors**

Check **Assign colors** to specify that the style colors of each
classification will be automatically assigned. Default is checked. When
checked, the corresponding **Color Schemes Image** option shows the
color scheme being used. When selecting a color scheme, it is
immediately applied to the styles in the top grid. The first item in the
grid gets the first color in the color scheme, the second item gets the
second color, and so on. If there are more items in the grid than
color-scheme colors, the process of assigning colors wraps back to the
first color in the color scheme. The act of selecting a different color
scheme does not reapply the base style or size ramping to the top
grid. Only the colors are adjusted.

**Assign translucencies**

Check **Assign translucencies** to ramp translucency values. Default is
unchecked. When checked, ramped translucency values are automatically
assigned to all the thematic classes (except Other class) when:

- **Classify** button is clicked
- **Base style** is changed
- Values in the From and To fields can be changed

The From and To fields display the range of the translucency values to
be applied when the style is rendered. This value is an integer
(representing %) between 0-100, where:

0 - complete opacity

100 - complete transparency

Enter a value at an interval of 5%. Both the From and To fields are
defaulted to the translucency value of the base style.

**Assign sizes / Assign widths**

Check to ramp the size of a point and text styles or the width of a
linear style. When unchecked, the automatic assignment of style
information to the thematic classes ignores the size / width ramping and
defaults to the size / width of the base style for all thematic classes.
When checked, the From and To fields are enabled. The **Assign sizes**
checkbox is available when the style is a point style, a text style, or
a compound style that has a point style in it (size applies to point and
text styles only). The **Assign widths** checkbox is available when the
style is a linear style or a compound style that has a linear style and
does not have a point style (width applies to linear styles only, not
boundaries). When the style is an area style, the checkbox and the From
/ To fields are not shown.

The **Assign sizes / widths** From and To lists provide a list of values
for size or width. When a size or width is selected, it is immediately
applied to the styles in the top grid. The first item in the grid is
assigned the From size / width value, the second item is assigned the
next calculated size / width value, and so on. The From field default is
the size / width of the base style.

**Assign scales**

Check to ramp the scale (scale here means a multiplier) of a 3D symbol
point style. The **Assign scales** checkbox is visible when 3D product
is loaded on the system and the geometry type is either a compound or
point type. The checkbox is enabled only when all the styles in the grid
are symbol point styles that have a 3D object associated or a compound
style that has a symbol point style with a 3D object associated. When
**Assign scales** is checked, ramped scale values are automatically
assigned to all the thematic classes (except Other class) when:

- **Classify button** is clicked
- **Base style** is changed
- Values in the From and To text boxes are changed
- This checkbox is moved from unchecked to checked

The From and To fields are enabled only when the checkbox is checked.
When you change From scale value, the ramped values are immediately
applied to the styles in the top grid. The first item in the grid is
assigned the From scale value, the second item is assigned the next
calculated scale value, and so on. The From value default is the scale
of the base style. The value must be something greater than 0 (0 or less
is an error). It can be less than 1.0, for example 0.5.

**Top grid**

Displays a list of unique values, corresponding styles, labels (for the
legend entry), counts, and display states. The grid is enabled only when
the selected legend entry is a valid one. You can insert new rows into
the bottom of the grid. The grid contains the following columns:

**Display state** checkboxes

Check or uncheck to set the display state of the legend entry in both
the legend and the map window. Default is checked - legend entry is
visible and display mode is on. A single click on the column header
above the checkboxes will check or uncheck all rows.

**Style**

If you want to independently define the look of each value on the
thematic display, click the **Style** button next to the appropriate
value. Using the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}** dialog, you can set a different
[style](javascript:toggleInline('131087') "style"){#h131087
.expandinginlinetemplate target="_self"}[ A collection of display
properties, such as the color, weight, pattern of a line, and so on,
that you can apply to feature classes, queries, and thematic displays.
The style properties available for a feature class depend on the
geometry type of the feature class.]{#d131087 .expandinginline
style="display:none"} for each value. The Style bitmap displays a
preview of the style for the thematic classes (for lines it is
horizontal, and for areas it is a rectangle).

**Value**

Displays the unique values for the selected attribute. You may edit the
values. When a value is edited, the new value is validated for
uniqueness among all rows in the **Value** column. After validation, the
**Count** column is updated with the record count corresponding to the
new value entered. The **Label** field is also updated with the new
value if the record is new (it is not updated if you are editing a
value). The **Other** row is also updated (record count). Sort this
column by clicking on the **Value** header name; first click sorts in
ascending order, second click sorts in descending order.

**Label**

Displays the label for the unique value sub-legend entry (editable). The
column can have duplicate values, but null values are not allowed. The
label by default is set with the descriptions from the Picklist table if
the selected attribute has a Picklist table defined; otherwise, it is
set with the unique values. Sort this column by clicking on the
**Label** header name; first click sorts in ascending order, second
click sorts in descending order.

**Count**

Displays the count of records (read-only), which can be shown as an
absolute record count or by percentages depending on the selection of
the **Show count as percentage** checkbox. This column is updated
automatically when the **Value** field or **Show count** as percent
value changes. Sort this column by clicking on the **Count** header
name; first click sorts in ascending order, second click sorts in
descending order.

**Bottom grid**

Displays information for the **Other** item. The grid does not display
the **Value** column, the row cannot be edited or deleted, and new items
cannot be added. The count value in this grid represents the rows that
are not part of any of the unique value classes defined in the **Top
grid**. This count value is updated automatically whenever the **Top
grid** is edited. You can switch on or off the **Display state**
checkbox. Default is off.

**Right-click menu**

Right-click the **Top grid** to open a menu containing the following
items:

**Ramp Colors**

Select to assign a color for each unique value based on a smooth
transition between the first and last colors.

**Ramp Sizes / Widths**

Select to ramp the sizes / widths, which ramps the size / width from the
top item in the grid to the bottom item in the grid. If no item is
selected or only one item is selected, the ramp is performed from the
top item to the bottom item in the grid.

**Ramp Scales**

Select to ramp the scale values from the top selected item to the bottom
selected item (you should get the scale from the first and last item,
then ramp). The enabling conditions and the appearance of this item in
the menu are the same conditions as defined with the **Assign Scales**
checkbox.

**Ramp Translucencies**

Select to ramp the translucency values from the top selected item to the
bottom selected item (you should get translucency from the first and
last item, then ramp).

**Select Style**

Open the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_3
.jumptemplate target="_self"}** dialog to edit the style. Enabled only
when a single row is selected (containing a thematic class).

**Save Styles**

Save the thematic styles in a style folder in the **[Save
Styles](name_legendrename_legend_dialog_.htm "Name/Rename Dialog Box"){#h266571
.jumptemplate target="_self"}** dialog. The style folder is saved with
the user-specified name under the root Styles folder. Each individual
thematic style saved in the folder is saved with the corresponding
thematic value. Enabled only when the grid is populated.

**Load Styles**

Select to load styles with a matching geometry type from the specified
style folder on the **[Select Style
Folder](Select_Style_Folder_DB.htm "Select Style Folder Dialog"){#h265675
.jumptemplate target="_self"}** dialog. Check the **Match style names
with thematic classes** checkbox on this dialog to specify if the option
has to use the style names to override the thematic styles. Clicking
**OK i**n this dialog overrides the styles of the thematic classes with
those from the selected style folder. Only the styles with a matching
geometry type are loaded. When checked, the option tries to match the
thematic Value with the matching style name before overriding the style.
When unchecked, styles are loaded top-down in the thematic grid. Enabled
only when the grid is populated.

**Delete**

Deletes the selected items. Enabled when one or more thematic classes in
the grid are selected.

**Show count as percent**

When checked, the value in the **Count** column of both grids are shown
in terms of the percentage of records. When unchecked, the grid displays
the number of records.

**Class label**

Displays the number of the selected row in the top grid and the total
number of classes, which includes the **Other** class defined in the
bottom grid.

 
