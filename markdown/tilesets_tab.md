###### Tilesets Tab {#t342942 .heading6}

If your output type is *Export to file*, you can optionally define one
or more *tilesets* which will let you tile your data.

This tab lets you specify tileset area features from the source
connections that are used to clip the exported data into distinct files
when outputting to an export format.  A tileset may be defined by any
area feature class that has at least one text attribute. When a feature
class is exported using a tileset, it will first be clipped by the
tileset geometries, and then output to an export file that is named by
using the text attribute.

As an example, consider outputting a road network using county
boundaries as a tileset. You could name the tileset *Counties*, and
specify the *Counties* feature class as the tileset area feature. If
more than one geometry column exists for the feature class, you would
select which geometry column to use as the tileset boundaries. The
**Name Column** specifies which text attribute is used to name the
output export files. In this case, COUNTY_NAME was chosen so that the
roads are split into files that are named after the counties in which
the roads reside.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If your output type is **Output to
database** rather than **Export to file**, this tab is not used.

### Tab Options {#tab-options .heading3}

**Tileset definitions**

This grid lets you define one or more tilesets.  A new row is always
available at the bottom of the grid for additions.  To delete a tileset,
select the row and press DELETE.  The Tileset grid contains the
following cells:

**Name**

The user-specified name of the tileset.

**Tileset Area Feature**

Any area feature with at least one text attribute.  When you click this
cell, a drop-down list is displayed that lets you select from a list of
available area features.  The tileset area feature geometry is used to
clip the exported data.  A user-specified text attribute from the
tileset area feature is used to name the exported tileset files.

**Geometry Column**

The name of the geometry column to use as the tileset boundaries.  When
you click this cell, a drop-down list is displayed that lets you select
from a list of available geometry columns.  The default is the primary
geometry column.

**Name Column**

Specifies which text attribute is used to name the output export files.
 When you click this cell, a drop-down list is displayed that lets you
select (and edit, if necessary) a name from a list of available column
names.

**Filter**

A simple attribute filter (that is, a *where* clause) that reduces the
features used as tiles. You enter the filter manually, and the syntax is
not validated.

**Clip First**

This check box specifies whether the data is to be clipped before or
after the transformations are applied.  When checked, the data is
clipped before the transformations are applied.  This generally results
in faster processing since the data is reduced before transforming.
 When unchecked, the data is clipped last, after all other
transformations have been applied.
