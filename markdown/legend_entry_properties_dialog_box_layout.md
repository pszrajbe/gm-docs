## Legend Entry Properties Dialog Box (Layout Window) {#t132216 .heading2}

(Layout Window Only)

Use this dialog box, which is accessed from the [Insert
Legend](insert_legend_dialog_box.htm "Insert Legend Dialog Box"){#h132205
.jumptemplate target="_self"} and [Layout Legend
Properties](layout_legend_properties_dialog_box.htm "Layout Legend Properties Dialog Box"){#h132209
.jumptemplate target="_self"} dialog boxes or from right-click menus, to
customize the properties and appearance of the layout legend.  The
options available on this dialog box will vary based on the geometry
type of the legend entry you have selected for editing.

### Dialog Box Options {#dialog-box-options .heading3}

**Name**

Define the legend entry name that will appear in the layout legend.  The
default name is the name of the feature as defined in the originating
map window.

**Type**

Identifies the geometry type of the layout legend entry selected.  This
is a read-only field.  The available types are **Area**, **Compound**,
**Line**, **Point**, and **Text**. Note that thematic headings and
raster entries display as thematic geometry type.

**Key style**

Select a key style for compound geometry types from the drop-down list.
 Available options include **Area**, **Line**, and **Point**.  The
default style is **Area**.  This option is only available when the
selected legend entry is a compound geometry type.

**Override default graphic key**

Check to override the default graphic key definitions specified on the
**Legend Properties** dialog box.  This option is unchecked by default.
Note that for thematic headings and raster entries, this override option
is disabled.

**Height**

Define the height of the legend key.  Values must be greater than zero
(0).  The units of measure are those specified by the **Distance**
setting on the Layout tab of the **Options** dialog box.  Default
heights for **Area** and **Line** (including **Compound**) geometries
are defined on the **Legend Properties** dialog box. Default heights for
**Point** and **Text** (including **Compound**) geometries are
individually calculated based on the feature's style definition in the
originating map window.  This option is available when the selected
legend entry is an **Area**, **Line**, **Point**, or **Text** (including
**Compound**) geometry type.  This option is enabled only when the
**Override default graphic key** option is checked.

**Width**

Define the width of the legend key.  Values must be greater than zero
(0).  The units of measure are those specified by the **Distance**
setting on the Layout tab of the **Options** dialog box.  Default widths
for line and area (including compound) geometries are defined on the
[Legend
Properties](legend_properties_dialog_box_layout.htm "Legend Properties Dialog Box (Layout)"){#h132211
.jumptemplate target="_self"} dialog box. Default widths for **Point**
and **Text** (including compound) geometries are individually calculated
based on the feature's style definition in the originating map window.
 This option is available when the selected legend entry is an **Area**,
**Line**, or **Point** (including **Compound**) geometry type.  This
option is enabled only when the **Override default graphic key** option
is checked.

**Shape**

Define the shape of the line and area legend keys.  Shape defaults are
defined on the [Legend
Properties](legend_properties_dialog_box_layout.htm "Legend Properties Dialog Box (Layout)"){#h132211_2
.jumptemplate target="_self"} dialog box. Line shape options are
**Curve**, **Horizontal**, and **Zig- Zag**.  Area shape options are
**Rectangle**, **Manmade**, **Ellipse**, **Lake/Pond**, and
**Natural**. This option is available when the selected legend entry is
a **Line** or **Area** (including **Compound**) geometry type.  This
option is enabled only when the **Override default graphic key** option
is checked.

**Text**

Specify the text string that will appear as the legend key.  The default
value is a single character, the letter \"A\".  This option supports
multiple characters, which may require that the **Width** value be
increased to accommodate all of the characters at their specific font
sizes.  This option is available when the selected legend entry is a
**Text** geometry type.  This option is enabled only when the **Override
default graphic key** option is checked.

**Preview**

Provides a preview of the key definitions, determined by their
respective settings.  The white background in the preview illustrates
the dimensions of the key.  Line and area legend keys portray a
representative illustration of a particular feature.  The size of the
key is not representative of the size of the feature.  Point and text
legend keys also portray an illustration of a particular feature.
 However, the default size of these keys is based on the point and text
sizes defined for these features in the originating map window.  The
legend key size is directly related to the feature size. Changing the
key size does not change the feature size in the legend.  If the key
size is less than the point or text size, the graphic depicting the
point or text feature will be cropped.
