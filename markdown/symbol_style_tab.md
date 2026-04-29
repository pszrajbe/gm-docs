## Symbol Style Tab {#t131048 .heading2}

The **Symbol Style** tab of the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box allows you to view and define
the properties of a symbol style.  The symbol style type is of the point
style class.  A symbol is any of a number of data formats produced by
GeoMedia and other software products that contain symbolized vector
drawings intended for display at point locations within a larger
drawing.

For more information on the **Advanced** tab, see the [Advanced Tab
(Style
Properties)](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006
.jumptemplate target="_self"} topic.

### Tab Options {#tab-options .heading3}

**Type**

Displays the type of symbol being selected.  Select a type from the
drop-down list.  The default is **(Predefined)**.

**Source**

Displays the source information for a symbol and allows you to type a
source path to the file or to select one using the **Browse** button.
 For predefined symbol types, this field is not enabled.  This is a
required field for all symbol types - source information must be
specified.  When the source information is selected using the **Browse**
button and dialog box, the information is displayed according to the
type of symbol selected.  For multi-symbol files, the fully qualified
filename is displayed in the **Source** field, and the **Name**
drop-down list is populated with the list of all symbols contained in
the library with the first selected.  For single-symbol files, the full
file name is put in the Source field and the Name field is cleared and
disabled.

**Name**

Displays the name of the chosen symbol, and allows you to select a
symbol from the drop-down list.  The drop-down lists the names in
alphabetical order.  When **(Predefined)** is selected as the **Type**,
the **Name** drop-down list is populated with a list of predefined
symbols delivered with the product.

**Size**

Enter the size of the symbol.  The size value is applied to the greater
of the two dimensions (height or width), so therefore, if a symbol is
wider than it is high, the size value will be applied to the width of
the symbol rather than the height.  The default size is 5.0 points in
paper space.  The units of measure applied to the size are the **Symbol
size** units specified on the **[Style
Units](style_units_dialog_box.htm "Style Units Dialog Box"){#h131041
.jumptemplate target="_self"}** dialog box.  For the GeoMedia Desktop
tiers, this option is also available as a common style property on the
**[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}** dialog box.

**Define override color**

Check this check box to override the colors of the symbol.  The default
setting for this option is unchecked.  For the GeoMedia Desktop tiers,
this option is also available as a common style property on the
**[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_3
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039_2
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_4
.jumptemplate target="_self"}** dialog box.

**Override color**

Click to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box and to select a color to be
used to override all colors of the symbol when the style is rendered.
 For a new symbol style or an existing symbol style where the override
color was not specified, the default override color is black.

**Translucency**

If you are using a **Predefined** symbol type, you can type or use the
up/down arrows to set the value of translucency to be applied to all
colors on the symbol.  You can only apply a translucency value to a
symbol that is of the **Predefined** type.  This value is an integer
between 0-100, where the value of 0 indicates complete opacity and the
value of 100 indicates complete transparency.   The default is 0.

**Rotation**

Set the rotation angle in degrees that will be applied to the symbol
about a placement point.  The value must be between 0-360 and must be
specified in degrees.  You can type a new value or select from the list
of available values.  The default is 0.0 degrees.

**Position**

**Alignment**

Click to open a matrix containing nine alignment options.  **Alignment**
is the alignment of the symbol relative to the origin of the geometry.
 Select the alignment by clicking on the appropriate button.  The
**Alignment** button displays the current alignment setting of the
symbol at the placement point.  The default is **Center-Center**.

**Offset X**

Type the offset of the symbol in X from the placement point.  This value
may be a positive or negative value.  The default **Offset X** is 0.0
mm.

**Offset Y**

Type the offset of the symbol in Y from the placement point.  This value
may be a positive or negative value.  The default **Offset Y** is 0.0
mm.

**Display attribute value in symbol frame**

In the case of parametric Scalable Vector Graphics (SVG) symbols, this
check box and field are enabled to allow support for a single text
replacement within each symbol.  (It is disabled for non-parametric SVG
or any other non-parametric symbols.)  If such a text element exists in
the chosen symbol, then an attribute may be chosen for association with
this text element.  As the symbol is drawn for a feature, the designated
text within the symbol is substituted with the value of the designated
attribute for that feature.  Because this option requires a link to a
feature, it is only accessible when viewing style properties of an
existing legend entry.

The drop-down list displays the appropriate attribute names
alphabetically, if available.  The default value is the first attribute
name.  The corresponding attribute value is used as the first text
parameter value of the symbol.  This field supports a functional
attribute expression, which can be entered in the **Properties** grid on
the **Advanced** tab.  (The name of the property varies depending on the
symbol.)  The field will display (Expression) if the symbol parameter
value is a functional attribute.  Multiple symbol parameters or non-text
parameters are not currently supported.

**Rotation options**

Specify the options to be applied to the symbol after the symbol
rotation has been applied.

**Ignore map rotation**

Check this check box to indicate that the symbol will not rotate when
the map window is rotated, but will instead use the specified rotation.
For a new symbol style, the default is unchecked.

**Ignore geometry orientation**

Check this check box to indicate that the orientation of the feature
geometry will not be used in the rotation of the symbol.  The specified
rotation will be used instead.  For a new symbol style, the default is
unchecked.

**Always keep upright**

Check this check box to indicate that the symbol will be kept pointing
upright, always reading right-side up.  For a new symbol style, the
default is unchecked.
