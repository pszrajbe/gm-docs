## Geometry Information Right-Click Menu {#t131272 .heading2}

While the **[Geometry
Information](displaying_geometry_information.htm "Displaying Geometry Information in GeoMedia Professional"){#h131265
.jumptemplate target="_self"}** command is active, click the right-click
button to open the right-click editing menu.  This menu lets you edit
the selected geometry in the treeview of the **Geometry Information**
dialog box if the selected feature is from a read-write warehouse.

### Menu Options {#menu-options .heading3}

**Delete**

Select to delete a geometry from a collection or a hole polygon from a
boundary geometry.  This command is enabled when the selected geometry
is part of a geometry collection or part of the holes collection in a
boundary geometry.  You can also delete a vertex from most geometry
types.  However, **Delete** is not enabled when you select a vertex in a
composite geometry whose deletion would affect the connectivity of the
constituent elements making up that composite geometry or select a
vertex on an arc.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If only one geometry remains in
the collection after a delete action, the collection is converted to the
corresponding geometry.  If all the hole polygons in a boundary geometry
are deleted, it is converted to a polygon or composite polygon geometry

**Reverse**

Select to change the direction of the vertices making up the geometry.
 This command is enabled for all polylines, composite polylines, arcs,
and lines.

**Move to top**

Select to move the selected geometry within the geometry collection or
holes collection to the top of the treeview.

**Move up**

Select to move the selected geometry within the geometry collection or
holes collection up one position in the treeview.

**Move down**

Select to move the selected geometry within the geometry collection or
holes collection down one position in the treeview.

**Move to bottom**

Select to move the selected geometry within the geometry collection or
holes collection to the bottom of the treeview.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **Delete** and various
**Move** menu options are enabled for constituent items in standard text
collections and nested text collections.  However, these options are not
available with composite text collections because the reordering and
deletion of individual text point geometries in such collections will
affect the integrity of the text string.

###  {#section .heading3}
