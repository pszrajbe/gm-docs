##### Applying Distance/Cost - Surface {#t367206 .heading5}

The power of distance or cost measurement with grid-based GIS comes from
the ability to incorporate the \"z\" component (often elevation) of
terrain. A cell values in a grid surface layer represent each grid
cell\'s average elevation. The change in values between adjacent cells
is used to incorporate elevation change into length/distance/cost
calculations.

Use the **Over surface layer** option to specify a Digital Elevation
Model ([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}) or other surface grid layer to be used for the vertical
component of the distance calculation. The surface layer values may be
of [fixed point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or [floating
point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data type. The data units of the grid
layer must be either metric or Imperial data units.

Restrict the direction of movement to level and uphill directions with
the **Uphill** option. Restrict the direction of movement to level and
downhill directions with the **Downhill** option.

[]{#o371472}

###### Measuring Distance Over a Surface (Creating a Buffer) {#t371472 .heading6}

The **Distance/Cost** command with the **Over surface layer** option is
used to calculate distance, taking into account both the horizontal and
the vertical difference between adjacent cells. A surface layer is
typically a DEM. The values of the DEM are the vertical component, while
the cell length is the horizontal component.

Each cell in the resulting grid layer will contain a value that
represents the distance of that cell from the nearest source point in
the units of measure specified by the **Maximum distance** option.

[]{#o371473}

###### Measure Distance Uphill or Downhill {#t371473 .heading6}

The **Over surface layer** option can be used to restrict the direction
of movement of the distance or cost measurement. Movement can be
restricted with the **Uphill** and **Downhill** options. The **Uphill**
option restricts the direction of distance measurement to neighboring
cells with higher elevation values, while the **Downhill** option
restricts the direction of distance measurement to neighboring cells
with lower elevation values.

These options are useful for modeling the path of gas releases, liquid
spills, ski runs, and so on.

[Distance/Cost
Examples](distancecost-example.htm "Distance/Cost Example"){#h367737
.jumptemplate target="_self"}
