#### Update Geometry Z Value(s) {#t367316 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Update Geometry Z Value(s).**

Often when vector data is captured, it contains no Z value data (i.e.,
the Z-values of all coordinates are 0).  **Update Geometry Z Value(s)**
takes the values (whether zone or attribute) in a Grid layer (such as an
SDTS file or a rasterized feature), and populates the Z value of all
vertices within a feature class's geometry that fall within the bounds
of that Grid layer.

### Inputs {#inputs .heading3}

**Update Geometry Z Value(s)** requires two inputs:

- From the **Update features in** drop-down list, select a read/write
  feature class or query that contains one of the following geometry
  types:  point, line, area, or compound.  Any spatial filters that
  exist on the recordsets of the selected feature class or query will be
  honored.
- For the **Source layer**, select a continuous surface layer from the
  active Study Area.

### Results {#results .heading3}

When the user clicks **OK**, **Update Geometry Z Value(s)** will cycle
through the selected feature class and update the Z value of every
vertex in the feature class based upon the (X, Y) location in the input
grid layer.  If a vertex within an instance of the input feature class
or query falls outside the selected grid layer, the Z value will not be
updated.  Upon completion, the command will display an informational
dialog that will report how many vertices were updated and how many
vertices were not updated.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} To display a higher degree of
accuracy in the geometry information, use the **GeoWorkspace Coordinate
System** command in GeoMedia Desktop.  On the **GeoWorkspace Coordinate
System** dialog, click the **Units and Formats** tab.  In the **Default
units and precisions** frame, set the **Height** precision to .123456.

![](o368006.png){#f368006 .hgdalloutputslinkedgeomediatemplate
height="278" width="399" vspace="0" hspace="0" align="bottom"
border="0"}

Now when you view the point information you will see:

![](o368007.png){#f368007 .hgdalloutputslinkedgeomediatemplate
height="194" width="242" vspace="0" hspace="0" align="bottom"
border="0"}

### Details {#details .heading3}

**Update features in**

Select a feature class or query from the drop-down list that contains
point, line, area, or compound feature classes or read/write queries.

**Name**

Specify the input grid layer of continuous data from which Z values are
copied.

**Attribute**

Specify the input grid layer attribute from which Z values are to be
determined.

[Update Geometry Z Value(s)
Examples](update_geometry_z_values-examples.htm "Update Geometry Z Value(s) Examples"){#h368008
.jumptemplate target="_self"}
