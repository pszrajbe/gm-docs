## Image Style Tab {#t131060 .heading2}

The **Image Style** tab of the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box allows you to view and define
properties of an image style.  An image style type is of the image style
class and provides display capability for imagery.

For more information on the **Advanced** tab, see the **[Advanced Tab
(Style
Properties)](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006
.jumptemplate target="_self"}** topic.

### Tab Options {#tab-options .heading3}

**Translucency**

Type or use the up/down arrows to set the value of translucency to be
applied to all non-transparent colors.  This value is an integer between
0-100, where the value of 0 indicates complete opacity, and the value of
100 indicates complete transparency.   For a new image style, the
default is 0. The location of this option varies depending on which
product you are using. For the GeoMedia Desktop tiers, this option is
also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}** dialog box.

**Color and grayscale**

**Contrast/Contrast slider**

Displays and allows you to type the contrast value of an image on a
scale of -100 to 100 or to set the contrast by dragging the **Contrast
slider**.  Contrast applies to all image types except binary.  For a new
image style, the default contrast is 0.  Any valid change to the value
in the **Contrast** text box changes the position of the **Contrast
slider** accordingly.  The location of this option varies depending on
which product you are using. For the GeoMedia Desktop tiers, this option
is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_3
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039_2
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_4
.jumptemplate target="_self"}** dialog box.

**Brightness/Brightness slider**

Displays and allows you to type the brightness value of an image on a
scale of -100 to 100 or to set the brightness by dragging the
**Brightness slider**.  Brightness applies to all image types except
binary.  For a new image style, the default brightness is 0.  Any valid
change to the value in the **Brightness** text box changes the position
of the **Brightness slider** accordingly.  The location of this option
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

**Invert image**

Check this check box to specify that the image display should be
inverted, creating the effect of a negative.  **Invert image** applies
to all image types except binary.  The default setting is unchecked.

**Transparent color**

Check this check box to define a color as transparent.  Click the
**Color** button to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box and to select the color to be
displayed as transparent when the image is rendered.  For a new image or
for an existing image style where the color was not specified, the check
box is defaulted to unchecked, and the default color is White.

**Transparent pixel values**

Check this check box to define pixels as transparent pixels.  This
option is applicable only to color index and grayscale images.  The
default setting for this check box is unchecked.  When the check box is
checked, the **Pixel values** text box is enabled to show the pixels
defined as transparent and to allow you to type new pixel values.  Pixel
values range from 0 to 255.

**Color band assignments**

Use these fields to define which band from the image will be displayed
in the **Red**, **Green**, and **Blue** channels in the map window. The
default settings are *1, 2*, and *3* to display typical RGB or RGBN
format images as true color. Other common examples include *3, 2,* and
*1* to display BGR or BGRN format images as true color; *4, 1,* and *2*
to display RGBN format images as false color IR; and *4, 3,* and *2* to
display BGRN format images as false color IR.

**Binary**

**Foreground color**

Click to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902_2
.jumptemplate target="_self"}** dialog box and to select a color to be
used as the foreground color of a binary image.  For a new image style
or an existing image style where the color was not specified, the
default color is black.

**Background color**

Check this check box to define the background color for a binary image.
  When checked, the corresponding **Color** button is enabled, allowing
you to specify the background color.  For a new image style or an
existing image style where the color was not specified, the check box is
defaulted to unchecked.

**Swap Color**

Click to swap the foreground color and the background color, if defined,
of a binary image.  This button is enabled when the **Background color**
check box is checked.
