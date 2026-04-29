#### Triangulation {#t367101 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Interpolation \>
Triangulation.**

The **Triangulation** command uses a triangle-model-based interpolation
process to convert one or more feature classes into a Grid Analysis
layer.

A triangle model can be used to address the interpolation of sparsely
distributed data of varying densities into a surface. A triangle model
is a vector-based representation of the physical land surface or sea
bottom, made up of irregularly distributed points, lines, and areas with
three dimensional coordinates (x, y, and z) that are arranged in a
network of non-overlapping triangles. An advantage of using a triangle
model to create a surface is that the points of a model are distributed
variably based on an algorithm that determines which points are most
necessary to an accurate representation of the terrain. In this case,
the **Triangulation** command has been designed to convert vertices from
features into a triangle model for the purpose of generating a Grid
Analysis surface or elevation layer.

### Inputs {#inputs .heading3}

**Triangulation** uses Z value information from one or more feature
classes to create a continuous surface layer.

### Results {#results .heading3}

**Triangulation** generates a result layer of continuous surface data
values.

### Details {#details .heading3}

**Source features grid**

This grid contains three columns specifying the feature **Name**, **Z
value source**, and **Geomorphic** **type** of the features that will be
used to create the triangulated model for grid sampling.  The **Z value
source** can be retrieved from either the feature\'s geometry or an
attribute on the feature, depending on what is specified in the
properties.  The **Geomorphic type** column specifies how the vertices
of the feature are interpreted during the triangulation process.

**Add**

Opens the **[Add Source
Feature](triangulation-details.htm#o370781 "Add Source Feature Dialog Box and Source Feature Properties Dialog Box"){#h370782
.jumptemplate target="_self"}** [dialog
box](triangulation-details.htm#o370781 "Add Source Feature Dialog Box and Source Feature Properties Dialog Box"){#h370782_2
.jumptemplate target="_self"} where you can add a feature to the grid.

**Remove**

Removes the selected feature(s) from the grid.  You can also use the
DELETE key to delete the selected feature.

**Properties**

Opens the **[Source Feature
Properties](triangulation-details.htm#o370781 "Add Source Feature Dialog Box and Source Feature Properties Dialog Box"){#h370782_3
.jumptemplate target="_self"}** [dialog
box](triangulation-details.htm#o370781 "Add Source Feature Dialog Box and Source Feature Properties Dialog Box"){#h370782_4
.jumptemplate target="_self"}.  You can also double click a feature in
the grid to display this dialog box.

**Details**

**Maximum edge length**:  Defines the greatest distance two points can
be apart and still participate in the same triangle edge of the
Triangulation model.  Specifically, triangle edges within the
Triangulation model will never have a length greater than this number.
 The default value for triangle edge length is the hypotenuse of the
sides of the Minimum Bounding Rectangle (MBR) defined by the current
Study Area.  This default value guarantees all points inside the Study
Area can be used to form an edge and complete coverage in the Study
Area.  If points should not logically be associated based on the data
source, the distance can be lowered.  The units for this field are
determined by the **Distance units** that are set on the **Units and
Formats** tab of the **GeoWorkspace Coordinate System** dialog box.

**Circular tolerance**:  Specify a distance value that will be used to
determine when two points should be considered spatially equal (and
therefore conflict).  If two or more points fall within the tolerance,
only the first point in the list is added to the model.  The remaining
points are discarded.  The default value is the cell resolution of the
active Study Area.  The units for this field are determined by the
**Distance units** that are set on the Units and Formats tab of the
GeoWorkspace Coordinate System dialog box

**Output precision**:  The Output precision option specifies the
precision of the interpolated values. Specify 5 to interpolate values to
the nearest multiple of 5; specify 0.01 to interpolate values to the
nearest multiple of 0.01.

**Output units:**  Specify the output units for the result layer.  All
source feature data are converted to the output units if necessary.  If
you select **None**, no conversion is performed, and all source units
are assumed to already be in the correct units.  The default value is
the height unit specified on the **Units and Formats** tab of the
GeoWorkspace coordinate system, provided the unit is a supported unit.
 If the GeoWorkspace coordinate system height unit is not a supported
unit, the default is **None**.

**Use clipping features**

Check this check box to enable the **Clipping features** treeview.
 Clipping areas act like mask maps or mask areas and therefore only
areas that fall spatially within these areas are interpolated.

**Result layer**

**Name**:  Specify the name of the output grid layer.  The default name
is Triangulation Result Layer.  For each run, a sequential number is
added to the name to ensure that the name is unique within the Study
Area.

**Place result in map window**:  Check this box to add the newly created
result layer to the current map window as a new legend entry upon
completion of processing.

[]{#o370781}

##### Add Source Feature Dialog Box and Source Feature Properties Dialog Box {#t370781 .heading5}

**Points**

**Feature**:  Select a point, line, or area feature to be used as a
point source in the interpolation process.

**Geomorphic type**:  Select a geomorphic type to be used to determine
how points are treated during the interpolation process.  The type
determines whether triangle edges can cross sets of points of other
types.

  ------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Regular**         Requires no special processing or behavior.  This type is valid for features of all geometry types.
  **Breaklines**      No triangles are created across a breakline.  Instead, triangle edges will trace a breakline and emanate outwards.  The Z value at each vertex is used in triangulation processing. This type is valid for line, area or compound features.
  **Contours**        Triangulation will be restricted to conform to contour lines.  This type is valid for line, area or compound features.
  **Edges**           No triangles are created outside any area feature that is defined as an edge.  For boundary geometries with holes, only the exterior perimeter is used to define the perimeter of the surface and interior holes are treated as obscure areas (see below for a description of the obscure areas geomorphic type). The z value at each vertex is used in triangulation processing.  This type is valid only for area or compound features.
  **Obscure areas**   No triangles are created inside any area feature instance that is defined as an obscure area.  For boundary geometries with holes, the exterior perimeter is used to define the obscure area and interior holes are ignored. The Z value at each vertex is used in triangulation processing. This type is valid only for area or compound features.
  ------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Z value**

**Geometry**:  Select this option if you want point Z values to be taken
from the Z value of the geometry of an input feature.  The Z units are
taken from the coordinate system of the input feature.

**Attribute**:  Select this option if you want point Z values to be
taken from an attribute.  Then select the attribute from the drop-down
list, and select the units.  All source units will be converted to
output units for use in the Triangulation model.

[Triangulation
Example](triangulation-example.htm "Triangulation Example"){#h367550
.jumptemplate target="_self"}
