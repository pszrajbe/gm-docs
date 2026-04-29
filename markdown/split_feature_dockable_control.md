## Split Feature Dockable Control {#t131615 .heading2}

This dockable control, which is accessed from the **[Vector \> Feature
\>
Split](splitting_features.htm "Splitting Features in GeoMedia Professional and GeoMedia Advantage"){#h131616
.jumptemplate target="_self"}** (GeoMedia Professional and GeoMedia
Advantage) command, allows you to select the split geometry type that is
appropriate for the geometry that is to be divided.

### Options {#options .heading3}

**Split by Point mode**

Select this mode only when splitting a single linear geometry feature.
To use this mode, you move the cursor to a point along a linear feature
to identify the location at which you want the split to occur; this
point is then highlighted.  To complete the split you simply click to
split the geometry at the highlighted point.

**Split by Polyline mode**

Select this mode to split a selected linear or contiguous areal geometry
into two separate features by specifying a polyline about which the
original geometry is to be divided.  (This is the default mode.)  You
split area features by digitizing an intersecting line across the
selected feature.  You can use existing geometry when digitizing an
intersecting line.  Splitting occurs along the intersection of the split
line and the feature to be split.  For areas, this is the portion of the
line that intersects the face of an area.

**Split by Polygon mode**

Select this mode primarily to split a geometry collection, either
heterogeneous or homogeneous.  (This mode can also be used for a single
linear or areal geometry.)  When you digitize a split polygon for a
split operation, the portions of the original geometry that fall inside
the polygon become a single feature, and the portions of the original
geometry that fall outside the split polygon are assigned to new
feature(s).

**Split by Existing Features**

Select this mode to select one or more existing features to be used as
the split geometry.  You can select the features for splitting by
clicking on them, by a fence select, or by a combination of both.
 **[PickQuick](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173
.jumptemplate target="_self"}** makes feature selection easy in
congested areas. The fence select honors the Inside or **Overlap Fence**
mode on the **Selection** group.  When the cursor is hovering over
features, only point, linear and area features are highlighted, and only
a highlighted feature can be selected.  Likewise, a fence select ignores
all the text features and the feature selected to be split.

You can select more than one split feature by holding down CTRL or SHIFT
during each click or each fence select.  You can also deselect a feature
by clicking on it again while holding CTRL or SHIFT.  All features are
deselected when you click in the map window where there is no feature.
 You can perform the split by double clicking or by selecting **Perform
Split** from a right-click menu.
