# GMLegendView Control

### Description

The **GMLegendView** control lets you graphically display and operate a
legend. The user interface is now separated from the **Legend** object
in order to provide the flexibility of displaying and operating a legend
in any container. Also, since the **Legend** object now supports
hierarchical legend entries, the **GMLegendView** control provides
tree-like views accordingly.

The **GMLegendView** control lets you drop the control into a container
and sets the available properties or calls the available methods in
order to display different styled legends. In GeoMedia, the control is
embedded into a generic child window of the **MapWindow** object to
implement a floating map legend, or the control is embedded into a
dialog bar of the **MapWindow** to implement a docked map legend.

Although the **GMLegendView** control does persist in the GeoWorkspace,
it actually stores most of the information it uses elsewhere. For
example, all of the general legend viewing characteristics that it
supports are stored in its associated **Legend** object, through the
[**Legend.PropertySet**](ms-its:GRHViewing.chm::/DY_PropertySet_Property.htm)
property.

An advantage of this approach is that a named legend as managed
throughout GeoMedia carries with it its own set of legend viewing
characteristics, which might be used by some (for example, another
GMLegendView control in another map window) but disregarded by others
(for example, a web application which has no need for a visible legend
view).

Characteristics specific to each individual legend entry must also of
course be persisted, and this occurs through the parallel legend entry
property,
[**LegendEntry.PropertySet**](ms-its:GRHViewing.chm::/DY_PropertySetLE_Property.htm).

A **Legend** object and two views are associated with the
**GMLegendView** control. In each view, the legend entries of the
**Legend** object are displayed in a treeview control, which represents
the hierarchical structure of the entries. Furthermore, the lines
linking the child items to their corresponding parent items and the
expand/collapse icons ( ![ ](expand_collapse.gif){vspace="0" hspace="0"
border="0"} ) can be hidden to simulate the traditional list view
representation of all legend entries.

The following functionality is also provided:

- Floating/Docking the legend.
- Changing the key size of each legend entry.
- Updating the title\'s font and color of each legend entry.
- In-place editing of the title and subtitle of each legend entry.
- Dragging and dropping multiple legend entries with an auto-scroll
  capability.
- Grouping multiple legend entries.
