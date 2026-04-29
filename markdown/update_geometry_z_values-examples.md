##### Update Geometry Z Value(s) Examples {#t367317 .heading5}

### Encoding a Linear Feature Class using a DEM {#encoding-a-linear-feature-class-using-a-dem .heading3}

In this example, an environmental planner wants to encode the Z values
within a linear feature class that contains rivers with the values from
a DEM.

![](o368009.png){#f368009 .hgdalloutputslinkedgeomediatemplate
height="169" width="280" vspace="0" hspace="0" align="bottom"
border="0"} ![](o368010.png){#f368010
.hgdalloutputslinkedgeomediatemplate height="230" width="220" vspace="0"
hspace="0" align="bottom" border="0"}

![](o368011.png){#f368011 .hgdalloutputslinkedgeomediatemplate
height="169" width="281" vspace="0" hspace="0" align="bottom"
border="0"} ![](o368012.png){#f368012
.hgdalloutputslinkedgeomediatemplate height="220" width="241" vspace="0"
hspace="0" align="bottom" border="0"}

**Update Geometry Z Value(s)** can be used to accomplish this task. The
Source feature -- From features in is set to the Rivers feature class.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Only Read/Write feature classes
will appear within this drop-down list).

The Source Grid layer -- Layer name is set to the appropriate DEM, and
in this case the Attributes drop-down list is left empty. Click **OK**
to execute the command.

In this particular example, the DEM does not encompass all of the
vertices within the linear feature class and as a result, the Z values
for those X/Y locations that fall outside the DEM are not updated with
new values (i.e. the Z value is not altered).

![](o368009.png){#f368009_1 .hgdalloutputslinkedgeomediatemplate
height="169" width="280" vspace="0" hspace="0" align="bottom"
border="0"} ![](o368013.png){#f368013
.hgdalloutputslinkedgeomediatemplate height="230" width="220" vspace="0"
hspace="0" align="bottom" border="0"}

### Encoding a Point Feature Class using an Elevation Attribute {#encoding-a-point-feature-class-using-an-elevation-attribute .heading3}

In this example, an urban planner has a Point Feature Class that has an
Elevation attribute. This attribute represents the elevation of each
point; however, the planner wants to move this value to the Z value
within the Geometry, thereby creating a feature class containing 3D
information.

  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------
  ![](o368014.png){#f368014 .hgdalloutputslinkedgeomediatemplate height="169" width="280" vspace="0" hspace="0" align="bottom" border="0"}   ![](o368015.png){#f368015 .hgdalloutputslinkedgeomediatemplate height="230" width="220" vspace="0" hspace="0" align="bottom" border="0"}   ![](o368016.png){#f368016 .hgdalloutputslinkedgeomediatemplate height="172" width="193" vspace="0" hspace="0" align="bottom" border="0"}
  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------

In this instance, the planner does not have a DEM; however, the
information needed to update the Z value is contained with the attribute
named Elevation. To move the information from the Elevation attribute to
the Z value within the geometry, the **Update Geometry Z Value(s)**
command can be used.

Use the **Rasterize Legend Entries** command to convert the Point
feature class named Monument_Points to a Grid Analysis layer. The
planner now has a Grid layer that can be used to update the Point
feature class.

The **Source feature -- From features in** is set to the
**Monument_Points** Feature Class.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Only read/write feature classes
will appear within this drop-down list.)  The **Source Grid layer --
Layer name** is set to the appropriate **Monument_Points**, and in this
case, the **Attributes** drop-down list is set to Elevation. Click
**OK** button to execute the command.

![](o368017.png){#f368017 .hgdalloutputslinkedgeomediatemplate
height="169" width="280" vspace="0" hspace="0" align="bottom"
border="0"} ![](o368018.png){#f368018
.hgdalloutputslinkedgeomediatemplate height="246" width="236" vspace="0"
hspace="0" align="bottom" border="0"}
