## Advanced Tab (Style Properties) {#t131007 .heading2}

This tab appears on the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box when certain styles are
selected.  It gives you a comprehensive tabular view of all aspects of
the style definition, as well as providing specifications of
attribute-based display override rules for each.  The grid contains one
row for each style property, with three columns of information
describing each property.  If animation is turned on, a fourth column is
presented for animation.  The grid also provides for the definition of a
default or fallback value in case the attribute-based assignment fails.
 You can edit the style properties in a generic fashion using standard
editors for known style property types, such as color, style definition,
or one of several enumerated types.  All unknown style properties are
treated as a key-in field of the appropriate type.  The Animation column
button displays the appropriate dialog boxes for defining animation on
the style property.

### Grid Options {#grid-options .heading3}

**Row selector**

Click this button to the left of each row to select a row in the grid.

**Property column**

This read-only column lists alphabetically all style properties of the
selected style (for example, Size, Color, and Rotation).  Hovering over
a cell in the **Property** column shows the property name and data type
(Boolean, Double, Text, and so forth) as a tool-tip.

**Default Value column**

This read-write column displays the default value of each style property
that is used as the default for displaying the feature.  These values
correspond directly to the settings available on the main style tab for
each style type.  To edit the default value of a property, click in the
column cell for the property to start the appropriate interface for the
property type.  For example, a button appears in the **Default Value**
column cell for the **Color** property that displays the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box for you to make a selection.
 Clicking in other cells might display a drop-down list of options or
make the cell active for direct key in.  These values can optionally be
overridden by an attribute-based expression placed in the **Attribute
Based** column.

**Attribute Based column**

By default this column is empty, but it can be populated with an
existing attribute value or an expression in the same grammar used with
the **Functional Attribute** system.  The attribute value or expression
is evaluated when used in display, with any non-null result overriding
the default property.  When you click in this column, a drop-down list
appears from which you can select from a list of available attributes,
or select the **Expressions** option. Selecting **Expressions** from the
list displays the
**[Expression](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
.jumptemplate target="_self"}** dialog box (same as the **Functional
Attribute** dialog box), which allows you to build an expression.
 Depending on the data type of the selected property, an entry is added
to the drop-down list for each available attribute that matches that
data type.

**Animation column**

This column displays the Animation state button, indicating the current
animation state for each style property.  The three states are as
follows:  Enabled, but not defined (gray light bulb), Enabled and
defined (yellow light bulb), and Not enabled (light bulb and entire
button are gray).  Selecting any of the buttons displays the
**[Animation](animation_(advanced_tab)_dialog_box.htm "Animation (Advanced Tab) Dialog Box"){#h131031
.jumptemplate target="_self"}** dialog box.  Animation cannot be defined
for the Locatable style property.
