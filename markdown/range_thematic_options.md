## Range Thematic Options {#t131086 .heading2}

These options allow you to define the look of your [thematic
display](javascript:toggleInline('130964') "thematic display"){#h130964
.expandinginlinetemplate target="_self"}[ Symbolizes geographic features
according to nongraphic attribute data through the use of color and
other user-defined display properties.]{#d130964 .expandinginline
style="display:none"} based on discrete ranges when **Range Thematic**
is the type of thematic display chosen on the **[Add Thematic Legend
Entry](add_thematic_entry_dialog_box.htm "Add Thematic Legend Entry Dialog Box"){#h130966
.jumptemplate target="_self"}** dialog box.

### Range Thematic Options {#range-thematic-options .heading3}

**Thematic classes**

Specify the following inputs that are required to produce the classes
for the range thematic.

**Attribute for classification**

Select, from the drop-down list of displayable attribute fields, an
attribute to produce the thematic classes from. If an attribute has an
alias name defined, it is displayed instead of the attribute name. The
data types supported are text, memo, byte, short, long, float, and
double.

**Retain existing styles**

Check this checkbox to retain the existing styles for the matching
thematic classes when the **Classify** button is clicked. The range
values (both the begin and end values) are used to determine if the new
thematic class is equivalent to the older one. If they are equivalent,
the older style is retained; otherwise, the new style is applied to the
thematic class. This checkbox is enabled only when the grid is
populated; by default it is unchecked.

**Classify**

Click to open the **Classify** dialog box to specify information about
the classifications.  This button is enabled when an attribute has been
selected.

**Thematic styles**

Specify the styles for the leaf legend entries of the range thematic
classes.  Any changes made to the parameters in this frame will
automatically update styles according to each thematic classification.

**Base style**

Click to open the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box to define the base style for
all style-related activities.  When the base style is edited, it is
immediately applied to all thematic classes in the top grid using the
current color and size schemes.  It is also set as the style for the
Other item in the bottom grid.

**Assign colors**

Check the **Assign colors** checkbox to specify that the style colors of
each classification will be automatically assigned.  This option is
checked by default.  When checked, the corresponding **Color Schemes
Image** box is enabled to show the color scheme being used. When
selecting a color scheme, it is immediately applied to the styles in the
top grid.  The first item in the grid will get the first color in the
color scheme.  The second item gets the second color, and so on.  If
there are more items in the grid than color-scheme colors, the process
of assigning colors wraps back to the first color in the color scheme.
 The act of selecting a different color scheme will not reapply the base
style or size ramping to the top grid.  Only the colors are adjusted.

**Assign translucencies**

Check the **Assign translucences** checkbox to ramp translucency values.
By default the check box is unchecked. If the **Assign translucencies**
checkbox is checked, ramped translucency values are automatically
assigned to all the thematic classes (except Other class) when:

- The **Classify** button is clicked
- The **Base style** is changed
- The values in the "From" and "To" text boxes can be changed

The Up/Down controls on the "From" and "To" text boxes, which are
enabled only when the checkbox is checked, display the range of the
translucency values to be applied when the style is rendered. This value
is an integer (representing %) between 0-100, where the value of 0
indicates complete opacity and the value of 100 indicates complete
transparency. You can key in a value or specify a value using the
up/down control at an interval of 5%. Both the "From" and "To" text
boxes are defaulted to the translucency value of the base style.

**Assign sizes/Assign widths**

Check this box to ramp the size of a point and text styles or the width
of a linear style.  If the item is unchecked, the automatic assignment
of style information to the thematic classes will ignore the size/width
ramping and will default to the size/width of the base style for all
thematic classes.  When checked, the **From** and **To** value text
boxes are enabled.  The **Assign sizes** checkbox is available if the
style is a point style, a text style, or a compound style that has a
point style in it (size applies to point and text styles only).  The
**Assign widths** checkbox is available if the style is a linear style
or a compound style that has a linear style and does not have a point
style (width applies to linear styles only, not boundaries).   If the
style is an area style, the check box and the **From/To** text boxes are
not displayed.

The **Assign sizes/widths** **From** and **To** drop-down lists provide
a list of valid values for size/width.  When a size or width is
selected, it is immediately applied to the styles in the top grid.  The
first item in the grid will be assigned the **From** size/width value.
 The second item will be assigned the next calculated size/width value,
and so on.  The default value of the **From** box is the size/width of
the base style.

**Assign scales**

Check this box to ramp the scale (scale here means a multiplier) of a 3D
symbol point style. The Assign scales checkbox is visible when the 3D
product is loaded on the system and the geometry type is either a
compound or point type. The checkbox is only enabled If all the styles
in the grid are symbol point styles that have a 3D object associated or
a compound style that has a symbol point style with a 3D object
associated. If the Assign scales checkbox is checked, ramped scale
values are automatically assigned to all the thematic classes (except
Other class) when:

- The **Classify button** is clicked
- The **Base style** is changed
- The values in the "From" and "To" text boxes are changed
- This checkbox is moved from unchecked to checked.

The Up/Down controls on the "From" and "To" text boxes are enabled only
when the check box is checked. When a "From" scale value is changed, the
ramped values are immediately applied to the styles in the top grid. The
first item in the grid will be assigned the "From" scale value. The
second item will be assigned the next calculated scale value, etc. The
default value of the "From" control is the scale of the base style. The
value must be something greater than 0 (0 or less will be flagged as an
error in the GUI). It can be less than 1.0, for example 0.5.

**Top grid**

Displays a list of range values, corresponding styles, labels (for the
legend entry), counts and display state. The grid is enabled only when
the legend entry selected is a valid one.  New rows can be inserted into
the bottom of the grid.  The grid contains the following columns:

**Display state checkboxes**

Check or uncheck this box to set the display state of the legend entry
in both the legend and the map window.  These boxes are checked by
default, making the legend entry visible and setting the display mode to
on. A single click on the column header above the checkboxes will check
or uncheck all rows.

If you want to independently define the look of each value on the
thematic display, click the Style button next to the appropriate value.
Using the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}** dialog box, you can set a different
[style](javascript:toggleInline('131087') "style"){#h131087
.expandinginlinetemplate target="_self"}[ A collection of display
properties, such as the color, weight, pattern of a line, and so on,
that you can apply to feature classes, queries, and thematic displays.
The style properties available for a feature class depend on the
geometry type of the feature class.]{#d131087 .expandinginline
style="display:none"} for each value.  The Style bitmap displays a
preview of the style for the thematic classes (for lines it will be
horizontal, and for areas it will be a rectangle.

**Begin value/End Value**

Displays the beginning and ending values for the thematic ranges of the
selected attribute.  You may edit the values.  While editing existing
ranges, validations and automatic adjustments with adjacent rows are
done to prevent range overlap.  After validation, the **Count** column
is updated automatically to reflect any change in the range.  For a new
row, the **Begin value** must be specified before the **End value**.
 Both of these values are validated to prevent overlaps.

These columns can be sorted by clicking on the **Begin value** or **End
value** header name.  The first click sorts the items in ascending
order, while the second click on the header sorts the items in
descending order.

The upper and lower range values will appear to overlap, as in the
following example of ranges:

Range1: 35.8 to 47.9

Range2: 47.9 to 52.0

Range3: 52.0 to 59.4

Range4: 59.4 to 70.9

To determine into which range a number falling exactly on the range
limit goes, for example 47.9, the values of the ranges are actually
determined by the software as follows:

Range1: \>= 35.8 and \<= 47.9

Range2: \> 47.9 and \<= 52.0

Range3: \> 52.0 and \<= 59.4

Range4: \> 59.4 and \<= 70.0

In this example, the number 47.9 would fall into the first range.

**Label**

This editable column displays the label for the range value sublegend
entry.  The column can have duplicate values, but null values are not
allowed.  By default, the label is set to **\[BeginValue\]** to
**\[EndValue\]** for new rows.  This column can be sorted by clicking on
the **Label** header name.  The first click sorts the items in ascending
order, while the second click on the header sorts the items in
descending order.

**Count**

This read-only column displays the count of the records, which can be
shown as an absolute record count or by percentages depending on the
selection of the **Show count** as percentage check box.  This column is
updated automatically when the **Begin value** or **End value** columns
are changed or when the **Show count as percent** check box value
changes.  This column can be sorted by clicking on the **Count** header
name.  The first click sorts the items in ascending order, while the
second click on the header sorts the items in descending order.

**Bottom grid**

Displays information for the **Other** item.  The grid does not display
the **Value** columns, the row cannot be edited or deleted, and new
items cannot be added.  The count value in this grid represents the rows
that are not part of any of the range classes defined in the **Top
grid**. This count value is updated automatically whenever the **Top
grid** is edited. The **Display state** check box can be switched on or
off.  It is off by default. When the **Classify** button is clicked, the
check box for the **Other** entry is checked by default.

**Right-click menu**

The **Top grid** supports a right-click menu containing the following
items:

**Ramp Colors**

Select to assign a color for each range value based on a smooth
transition between the first and last colors.

**Ramp Sizes/Widths** (name in menu is determined by geometry type)

Select to ramp the sizes/widths, which ramps the size/width from the top
item in the grid to the bottom item in the grid.  If no item is selected
or only one item is selected, then the ramp is performed from the top
item to the bottom item in the grid.

**Ramp Scales**

Select to ramp the scale values from the top selected item to the bottom
selected item (you should get the scale from the first and last item,
then ramp). The enabling conditions and the appearance of this item in
the menu are the same conditions as defined with the **Assign Scales**
check box above.

**Ramp Translucencies**

Select to ramp the translucency values from the top selected item to the
bottom selected item (you should get translucency from the first and
last item, then ramp).

**Select Style**

Select to open the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_3
.jumptemplate target="_self"}** dialog box to edit the individual style.
 This menu item is only enabled when a single row is selected
(containing a thematic class).

**Save Styles**

Select to save the thematic styles in a style folder on the **[Save
Styles](name_legendrename_legend_dialog_.htm "Name/Rename Dialog Box"){#h266571
.jumptemplate target="_self"}** dialog box. The style folder is saved
with the user-specified name under the root Styles folder. Each
individual thematic style saved in the folder is saved with the
corresponding thematic value. This option is enabled only when the grid
is populated.

**Load Styles**

Select to load styles with a matching geometry type from the specified
style folder on the **[Select Style
Folder](Select_Style_Folder_DB.htm "Select Style Folder Dialog"){#h265675
.jumptemplate target="_self"}** dialog box. The **Match style names with
thematic classes** check box on this dialog box lets you specify if the
option has to use the style names to override the thematic styles.
Clicking **OK** on this dialog box overrides the styles of the thematic
classes with those from the selected style folder. Only the styles with
a matching geometry type are loaded. If the check box is checked, the
option tries to match the thematic label with the matching style name
before overriding the style. If is unchecked, styles are loaded top-down
in the thematic grid. **Load Styles** is enabled only when the grid is
populated.

**Delete**

Deletes the selected items.  This command is enabled when one or more
thematic classes in the grid are selected.

**Show count as percent**

When checked, the value in the **Count** column of both grids are shown
in terms of the percentage of records.  If unchecked, the grid displays
the number of records.

**Class label**

Displays the number of the selected row in the top grid and the total
number of classes, which includes the **Other** class defined in the
bottom grid.
