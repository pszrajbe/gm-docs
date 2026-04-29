## Font Style Tab {#t131038 .heading2}

The **Font Style** tab of the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box allows you to view and define
properties of a font style.  The font style type is of the point style
class.

For more information on the **Advanced** tab, see the [Advanced Tab
(Style
Properties)](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006
.jumptemplate target="_self"} topic.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} All font characters are displayed
through common Microsoft text rendering techniques.  These techniques do
not recognize MicroStation-proprietary font resource files.  Such files
must be converted into a format understood by the GeoMedia software,
either a Microsoft-supported font or picture, or a GeoMedia-supported
symbol file format (for example, a MicroStation cell file).

### Tab Options {#tab-options .heading3}

**Font**

Select a font from a drop-down list of all available system fonts.  When
you select a font, the **Character** button displays a rendering of the
first index of the chosen font\'s character set.  The default font style
is Arial.  The location of this option varies depending on which product
you are using. For the GeoMedia Desktop tiers, this option is also
available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}** dialog box.

**Size**

Enter the size of the font.  For a new font style, the default size is
10.0 points in paper space.  The units of measure applied to the size
are the **Font size** units specified on the **[Style
Units](style_units_dialog_box.htm "Style Units Dialog Box"){#h131041
.jumptemplate target="_self"}** dialog box.  The location of this option
varies depending on which product you are using. For the GeoMedia
Desktop tiers, this option is also available as a common style property
on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_3
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039_2
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_4
.jumptemplate target="_self"}** dialog box.

**Character**

Click this button, which displays the chosen font symbol, to open a
pop-up dialog box that allows you to choose a font symbol.

**Color**

Click to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box and to select a color for the
font symbol.  For a new font style or an existing font style where the
color was not specified, the default color is black.  Otherwise, the
color is retrieved from the font style.  The location of this option
varies depending on which product you are using. For the GeoMedia
Desktop tiers, this option is also available as a common style property
on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_5
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039_3
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_6
.jumptemplate target="_self"}** dialog box.

**Translucency**

Use the up/down arrows to set the degree to which the font character is
to be translucent or **see-through**, with 0% indicating totally opaque
and 100% indicating totally transparent.  The default setting is 0%.

**Rotation**

Set the rotation angle in degrees that will be applied to the font about
a placement point.

**Position**

**Alignment**

Click to open a matrix containing nine alignment options.  **Alignment**
is the alignment of the font character relative to the origin of the
geometry.  Select the alignment by clicking on the appropriate button.
 The **Alignment** button displays the current alignment setting of the
font at the placement point.  For a new font style, the default is
**Center-Center**.

**Offset X**

Type the offset of the font in X from the placement point.  This value
may be a positive or negative value.  For a new font style, the default
**Offset X** is 0.0 mm.

**Offset Y**

Type the offset of the font in Y from the placement point.  This value
may be a positive or negative value.  For a new font style, the default
**Offset Y** is 0.0 mm.

**Display halo**

Check this check box to indicate that a halo will be displayed around
the font character.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The halo color can be modified in
a GeoMedia 3D window, but the width of the halo and the translucency of
the halo can be modified only in a 2D window.

**Color**

Click to open the **Color** dialog box and to select a color to be used
for the haloing effect.  This option is enabled only if **Display halo**
is checked.

**Size**

Select the size of the haloing effect using the drop-down list.  For a
new font style or an existing font style where haloing was not
specified, the default is 0.0 points in paper space.

**Rotation options**

Specify the options to be applied to the font character after the font
rotation has been applied.

**Ignore map rotation**

Check this check box to indicate that the font will not rotate when the
map window is rotated, but will use the specified rotation instead.  For
a new font style, the default is unchecked.

**Ignore geometry orientation**

Check this check box to indicate that the orientation of the feature
geometry will not be used in the rotation of the font.  The specified
rotation angle will be used instead.  For a new font style, the default
is to be unchecked.

**Always keep upright**

Check this check box to indicate that the font will be kept pointing
upright and always reading right-side up.  For a new font style, the
default is to be unchecked.
