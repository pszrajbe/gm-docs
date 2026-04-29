## Display Properties Dialog Box {#t131246 .heading2}

Select **Home \> Properties and Information \> [Map
Display](defining_display_properties_for_.htm "Defining Display Properties for the Map Window"){#h131243
.jumptemplate target="_self"}** to open the dialog box and to define
display properties for the map window graphics.

### Dialog Box Options {#dialog-box-options .heading3}

**Display scale**

Specifies the scale to which to zoom in or out in a map window. You can
select a scale from the drop-down list or type any valid scale value.
For example, selecting 50 from the drop-down list will cause the display
in the active map window to zoom in or out so that the resulting zoom
scale of the view is 1:50 (One unit of distance on the screen represents
50 units of distance on the ground). The current display scale is shown
in the GeoWorkspace in the lower-right corner of the Status bar.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  When you first open a
GeoWorkspace, such as the *USSampleData.gws*, various feature classes
may appear not to load properly to the legend, for example, Labels of
Major Cities, Major Cities, Interstates, and Highway Interchange.  These
feature classes have a *not loaded* legend key.  The actual legend key
does not load to the legend view initially because these feature classes
are all set to view by scale and are thus not visible.  The software
does not load data for a legend entry until/unless that legend entry is
within its display scale range.  This behavior thus allows large data
sets to be loaded quickly.  When you zoom in so that these features
become visible, the actual legend keys display in the legend.

**Nominal map scale**

Select a new map scale from the drop-down list or type a valid scale
value into the field. When the dialog box is opened, this field contains
the current nominal map scale. Map scale is a fixed scale factor used
for rendering feature symbology at a specific size. Style definition
settings for line weight, text size, and symbol size are rendered at
this scale when the **Style Scaling** menu item on the right-click menu
of the legend entry is set to **Paper**. With this option, you can
display a WYSIWYG view of the map data at the current map scale setting
of your GeoWorkspace.

**Rotation angle**

Select a new rotation angle of the map view from the drop-down list, or
type a valid rotation value into the field. Valid rotation values are
floating-point numbers. When the dialog box is opened, this field
contains the current rotation angle.

**Set style scaling for all legend entries to**

**View (size is true at any display scale)**

Select to set the **Style Scaling** menu item on the right-click menu of
all legend entries to **View**. The **View** setting means that the
style will stay the same as you zoom in and out.

**Paper (size is true at nominal map scale)**

Select to set the **Style Scaling** menu item on the right-click menu of
all legend entries to **Paper**. The **Paper** setting means that the
style will scale as you zoom in and out.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You do not have to select either
of these options, but if you do, only one may be selected. If neither
option is selected, the **Style Scaling** setting on the right-click
menu of each legend entry remains unchanged.

**Units**

Select the new angular units from the drop-down list. (When the dialog
box is opened, this field contains the current angular unit that is
specified on the **Units and Formats ([Units and Formats Tab in GeoMedia
Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **Coordinate System** dialog
box.) Changing the units converts the rotation value to the new units.

**Apply**

Click to apply all settings on the dialog box to the current map window.

**Reset**

Click to restore all settings to their original values.
