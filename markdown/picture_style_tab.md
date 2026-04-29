## Picture Style Tab {#t131046 .heading2}

The **Picture Style** tab of the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box allows you to view and define
properties of a picture style.  The picture style type is of the point
style class.

For more information on the **Advanced** tab, see the [Advanced Tab
(Style
Properties)](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006
.jumptemplate target="_self"} topic.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} All pictures, symbols, and fonts
used in point display are externally referenced. You cannot load a
bitmap as an embedded picture to the map view; it is always a file
reference.

### Tab Options {#tab-options .heading3}

**Picture**

Type a picture file name for display, or use the **Browse** button to
locate a picture file.  For new picture styles, this text box is blank
when first displayed.  For an existing picture style, the source
information is retrieved from the style.  You must provide a valid file
system path and a file that exists and is readable.

**Size**

Enter the size of the picture.  The size value is applied to the height
of the picture while maintaining the aspect ratio of the picture.  For a
new picture style, the default size is 10.0 points in paper space.  The
units of measure applied to the size are the **Symbol size** units
specified on the **[Style
Units](style_units_dialog_box.htm "Style Units Dialog Box"){#h131041
.jumptemplate target="_self"}** dialog box.  The location of this option
varies depending on which product you are using. For the GeoMedia
Desktop tiers, this option is also available as a common style property
on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}** dialog box.

**Define color for transparency**

Check this box to define a color as transparent.  If checked, the
**Transparent Color** and **Auto** buttons to the right of the check box
are enabled.  By default, this option is unchecked.

**Transparent color**

Click to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box and to select a color to be
displayed as transparent when the style is rendered.  When the
transparent color is defined for the first time (that is, a new style or
an existing style that did not have a transparent color defined), the
default color is white.  If the picture file has not been supplied and
the option enabled, the color also defaults to white.  Otherwise, the
transparent color defined with the style is used.

**Auto**

Click to use the picture file to deduce the background color of the
picture file.  If a background color is found, it is set as the
transparent color.  Otherwise, a message appears stating that the file
cannot be processed.

**Define override color**

Check this check box to override the non-transparent colors of the
picture.  For a new picture style, this option is not checked.

**Override color**

Click to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902_2
.jumptemplate target="_self"}** dialog box and to select a color to be
used to override all non-transparent colors of the picture when the
style is rendered.  For a new picture style or an existing picture style
where the override color was not specified, the default override color
is black.  Otherwise, it is retrieved from the picture style.

**Translucency**

Type or use the up/down arrows to set the value of translucency to be
applied to all non-transparent colors on the picture.  This value is an
integer between 0-100, where the value of 0 indicates complete opacity,
and the value of 100 indicates complete transparency.  For a new picture
style, the default is 0.

**Rotation**

Set the rotation angle in degrees that will be applied to the picture
about a placement point.  The value must be between 0-360 and must be
specified in Rotation Units.  You can type a new value or select from
the list of available values.  For a new picture style, the default is
0.0 degrees.

**Position**

**Alignment**

Click to open a matrix containing nine alignment options.  **Alignment**
is the alignment of the picture relative to the origin of the geometry.
 Select the alignment by clicking on the appropriate button.  The
**Alignment** button displays the current alignment setting of the
picture at the placement point.  For a new picture style, the default is
**Center-Center**.

**Offset X**

Type the offset of the picture in X from the placement point.  This
value may be a positive or negative value.  For a new picture style, the
default **Offset X** is 0.0 mm.

**Offset Y**

Type the offset of the picture in Y from the placement point.  This
value may be a positive or negative value.  For a new picture style, the
default **Offset Y** is 0.0 mm.

**Rotation options**

Specify the options to be applied to the picture after the picture
rotation has been applied.

**Ignore map rotation**

Check this check box to indicate that the picture will not rotate when
the map window is rotated, but will use the specified rotation instead.
For a new picture style, the default is unchecked.

**Ignore geometry orientation**

Check this check box to indicate that the orientation of the feature
geometry will not be used in the rotation of the picture.  The specified
rotation angle will be used instead.  For a new picture style, the
default is to be unchecked.

**Always keep upright**

Check this check box to indicate that the picture will be kept pointing
upright, always reading right-side up.  For a new picture style, the
default is to be unchecked.
