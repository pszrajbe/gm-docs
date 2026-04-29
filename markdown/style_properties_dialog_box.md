## Style Properties Dialog Box {#t130999 .heading2}

The **Style Properties** dialog box allows you to adjust an existing
style definition.  This can be something as simple as adjusting style
properties (for example, changing color) or something as powerful as
changing the basic style type (for example, changing from a symbol to a
picture) or altering the style composition (expanding a simple style
structure to a collection style structure, for example).  The dialog box
also allows you to select and define 3D style options on the **3D
settings** tab and allows you to replace the style definition with a
named style using the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box.

### Dialog Box Options {#dialog-box-options .heading3}

**Style composition**

This area displays the hierarchy of style components that constitute the
style for which this dialog was opened.  The treeview shows the display
state of the style (off or on).  You can manage (add, remove, replace)
components in this control using the context menu or tab.  Selecting an
item in this view will refresh the property options available for the
selected style.  The following items can be displayed in the **Style
composition** view:

- **Leaf style objects**.  These appear as the end points of the
  composition hierarchy. These objects carry the display characteristics
  of the resulting style. The resulting style image is the composition
  of all leaf style images, which are stacked in the order as they
  appear in the treeview.  Examples might be *Boundary*, *Fill*, *New
  Line Style*, and *New Point Style*.
- **Style collections**.  These allow you to group the style objects.
  You can add and remove collection items (which themselves can be
  styles or again collections) that are of the same style class.
  Collections are depicted by bold type in the composition hierarchy.
   Examples might be *Boundaries*, *Fills*, *Linear Styles*, and *Point
  Styles*.
- **Composite styles**.  These are predefined style structures.  You are
  not able to add or remove items appearing directly under composite
  styles (for example *Boundary Styles* and *Fill Styles*), as this
  structure is fixed by the registered style type.  Examples of these
  include the area style and compound style.  

A right -click menu appears when you right click on a menu item,
providing a shortcut to several commands.  For more information, see the
*[Style Properties Right-Click
Menu](style_properties_right_mouse_menu.htm "Style Properties Right-Click Menu"){#h131000
.jumptemplate target="_self"}* topic.

**Style composition toolbar**

The **Style composition** area contains a toolbar providing easy access
to the following composition tools:

**Preview Source**

Click to open a pull-down menu from which you can choose display options
for the **Style composition** treeview. With **Preview All**, the
preview control will always display the complete style (all components),
regardless of the treeview selection.  With **Preview Selected**, the
preview control will only display the style selected in the **Style
composition** treeview.

**Add Style**

Click to open a pull-down menu containing **New Style** and **Select
Style**.  If a root style is selected that is not a collection, **Add
style** will create a collection that contains the previous root style
plus the newly added style.  **New Style** immediately creates and adds
a new style into the selected collection or into the collection that
contains the selected style.  **Select Style** opens the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}** dialog box, from which you can pick a
style that will be added into the selected collection or into the
collection that contains the selected style.

**Delete Style**

Click to delete the selected style component.  You will be asked to
confirm the deletion.  This button is enabled only if a style is
selected in the treeview that is not the root or a composite (for
example, *Boundary Styles*, *Fill Styles*).

**Replace Style**

Opens the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_3
.jumptemplate target="_self"}** dialog box, where you can select a style
that will replace the currently selected style in the treeview.

**Move Up**

Moves the selected style up in the treeview.  This button is disabled if
the selected style or collection is first on its level.

**Move Down**

Moves the selected style down in the treeview.  This button is disabled
if the selected item cannot be moved any farther down.

**Animate Style**

Opens the **[Animate
Style](animate_style_dialog_box.htm "Animate Style Dialog Box"){#h131002
.jumptemplate target="_self"}** dialog box, where you can set the
animation properties of the root style. This button is disabled if the
root style is an image.

**Style Preview**

Displays a sample image of the styles.  The **Style Preview** has a
toolbar with the following buttons:

**Magnify**

Click to open a pull-down menu from which you can select a magnification
factor (50%, 100%, 200%, and so forth).

**Background Color**

Click to open a pop-up menu from which you can select a different
background color for the preview area.  The default background color is
light gray.  Select **More Colors** to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box, which gives you more options
for selecting a color.

**Show Origin**

Click to display or hide the origin location for point and text styles
using a crosshair.  This button is enabled only if a point, text, or
compound style is displayed in the **Style Preview**.  The default
setting for **Show Origin** is off.  The origin is visualized in the
exact center of the preview image.

**Select Sample Line Shape**

Click to open a drop-down list of line geometries.  The default setting
for the preview is a zigzag line.  This button is enabled only if a
linear type style is displayed in the **Style Preview**.

**Select Sample Area Shape**

Click to open a drop-down list of area geometries.  The default setting
for the preview is a rectangle.  This button is enabled only if an area
style type is displayed in the **Style Preview**.

**Style type**

Select from the drop-down list to further specify the style type for the
selected style class.  Changing the style type replaces the selected
style with a new one created from the specified style type.

**Properties (Style type) tabs**

Fields and options on the **Properties** tabs vary depending on the
style type selected. The tab title also reflects the selected style
type.  For more information, see the following topics:

- [Font Style Tab](font_style_tab.htm "Font Style Tab"){#h131037
  .jumptemplate target="_self"}
- [Picture Style
  Tab](picture_style_tab.htm "Picture Style Tab"){#h131045 .jumptemplate
  target="_self"}
- [Symbol Style Tab](symbol_style_tab.htm "Symbol Style Tab"){#h131047
  .jumptemplate target="_self"}
- [Bar Chart Style Tab](608356.htm "Bar Chart Style Tab"){#h609856
  .jumptemplate target="_self"}
- [Pie Chart Style Tab](608358.htm "Pie Chart Style Tab"){#h609857
  .jumptemplate target="_self"}
- [Simple Line Style
  Tab](simple_line_style_tab.htm "Simple Line Style Tab"){#h131043
  .jumptemplate target="_self"}
- [Dash Line Style
  Tab](dash_line_style_tab.htm "Dash Line Style Tab"){#h996805
  .jumptemplate target="_self"}
- [Pattern Line Style
  Tab](pattern_line_style_tab.htm "Pattern Line Style Tab"){#h131049
  .jumptemplate target="_self"}
- [Simple Fill Style
  Tab](simple_fill_style_tab.htm "Simple Fill Style Tab"){#h131051
  .jumptemplate target="_self"}
- [Hatch Fill Style
  Tab](hatch_fill_style_tab.htm "Hatch Fill Style Tab"){#h131053
  .jumptemplate target="_self"}
- [Pattern Fill Style
  Tab](pattern_fill_style_tab.htm "Pattern Fill Style Tab"){#h131055
  .jumptemplate target="_self"}
- [Gradient Fill Style
  Tab](604886.htm "Gradient Fill Style Tab"){#h604888 .jumptemplate
  target="_self"}
- [Text Style Tab](text_style_tab.htm "Text Style Tab"){#h131057
  .jumptemplate target="_self"}
- [Image Style Tab](image_style_tab.htm "Image Style Tab"){#h131059
  .jumptemplate target="_self"}
- [Advanced
  Tab](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006
  .jumptemplate target="_self"} - This tab appears with a grid of
  properties and default display values that depend on the selected
  style type.  For more information, see the *[Advanced
  Tab](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006_2
  .jumptemplate target="_self"}* topic.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Not all features described here
are available in the ERDAS APOLLO Data Manager Style Editor.

**Style drawing order**

This frame appears when a new collection style is created or an existing
collection style is selected.  It allows you to define the style drawing
mode.

**Order by feature**

Specifies that all the styles in the collection are drawn one feature
instance at a time (Feature 1 -- Style A, Style B. Feature 2 -- Style A,
Style B).

**Order by style**

Specifies that each style in the collection is drawn one style at a time
(Style A -- Feature 1, Feature 2. Style B -- Feature 1, Feature 2).
 After one style is processed, the next style in the collection is
processed for all features instances.  This option is only available on
root collections.

**Select single style component**

Specifies that only one style in the collection will be drawn for each
feature instance (Feature 1 -- Style B, Feature 2, Style B).  The
associated drop-down list provides a list of each of the styles within
the collection.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For more information on composite
linear styles and dash-gap sequences, see the *[Simple Line Style
Tab](simple_line_style_tab.htm "Simple Line Style Tab"){#h131043_2
.jumptemplate target="_self"}* topic.

**3D Settings tabs**

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} These tabs are available only when
GeoMedia 3D is installed.

Fields and options on the **3D Settings** tabs vary depending on the
style type selected. The tab title also reflects the selected style
type. For more information, see the following topics:

- [3D Settings Tab (Font
  Style)](312421.htm "3D Settings Tab (Font Style)"){#h320542
  .jumptemplate target="_self"}
- [3D Settings Tab (Hatch Fill
  Style)](316952.htm "3D Settings Tab (Hatch Fill Style)"){#h320540
  .jumptemplate target="_self"}
- [3D Settings Tab (Pattern Fill
  Style)](312456.htm "3D Settings Tab (Pattern Fill Style)"){#h320544
  .jumptemplate target="_self"}
- [3D Settings Tab (Pattern Line
  Style)](312466.htm "3D Settings Tab (Pattern Line Style)"){#h320545
  .jumptemplate target="_self"}
- [3D Settings Tab (Picture
  Style)](316959.htm "3D Settings Tab (Picture Style)"){#h320546
  .jumptemplate target="_self"}
- [3D Settings Tab (Simple Fill
  Style)](316965.htm "3D Settings Tab (Simple Fill Style)"){#h320547
  .jumptemplate target="_self"}
- [3D Settings Tab (Simple Line
  Style)](316975.htm "3D Settings Tab (Simple Line Style)"){#h320548
  .jumptemplate target="_self"}
- [3D Settings Tab (Symbol
  Style)](316976.htm "3D Settings Tab (Symbol Style)"){#h320549
  .jumptemplate target="_self"}
- [3D Settings Tab (Text
  Style)](316982.htm "3D Settings Tab (Text Style)"){#h320550
  .jumptemplate target="_self"}
