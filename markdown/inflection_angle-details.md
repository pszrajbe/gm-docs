#### Inflection/Angle {#t367296 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Inflection/Angle.**

The **Inflection/Angle** command uses as input a continuous surface
**Source layer** and creates a **Result layer** of values describing the
cross-sectional shape of the surface profile, based on a user-specified
viewing direction. For example, if north is specified, the profile will
run from west to east, looking north.

### Inputs {#inputs .heading3}

**Inflection/Angle** takes as input a **Source layer** of continuous
surface elevations, such as a Digital Elevation model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}). **Source layers** may contain either
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data values.

### Results {#results .heading3}

**Inflection/Angle** returns a **Result layer** of fixed-point data
values that characterize the cross-sectional profile, viewed from a
specified direction, of the input surface.

**Result layer** values can be specified as **Profile index** values or
as **Skyward angle** values.

The figure below shows three cells from a **Source layer** and the
profile values generated in the **Result layer** when the **Return:
Profile index** option is selected.

![](o367924.png){#f367924 .hgdalloutputslinkedgeomediatemplate
height="130" width="152" vspace="0" hspace="0" align="bottom"
border="0"}

The **Result layer** profile values are index values that range from
\"1\" to \"9\". The values represent the following profiles:

![](o367925.png){#f367925 .hgdalloutputslinkedgeomediatemplate
height="48" width="254" vspace="0" hspace="0" align="bottom" border="0"}

If the **Return: Skyward angle** option is selected, the **Result
layer** values, expressed in integers, represent the magnitude of the
skyward angle of the profile. For example:

![](o367926.png){#f367926 .hgdalloutputslinkedgeomediatemplate
height="55" width="268" vspace="0" hspace="0" align="bottom" border="0"}

### Details {#details .heading3}

The user must specify the **Direction** in which the profile is viewed:
North, Northeast, East, Southeast, South, Southwest, West, or Northwest.
For example, if the **Direction** is Southeast, the profile will run
Northeast-Southwest, looking Southeast.

The user can also, optionally, specify a **Minimum change** value, which
gives the threshold change in elevation after which a surface is no
longer considered flat. The default **Minimum change** value is \"0.\"

The result of a **Inflection/Angle** command can be combined with the
result of an **[Aspect](aspect-details.htm "Aspect"){#h367578
.jumptemplate target="_self"}** command to reveal the lowest slopes
facing in a particular direction.

**Inflection/Angle** can determine the shape and angle of the slope in a
specific direction for any location on the surface grid layer. The
**[Grade](grade-details.htm "Grade"){#h367577 .jumptemplate
target="_self"}** and **[Aspect](aspect-details.htm "Aspect"){#h367578_2
.jumptemplate target="_self"}** commands yield only the average slope
and direction for a given location.

**Inflection/Angle** can be used to create ridge and channel map layers.
It can also function as a uni-directional edge detector that filters out
edges in directions perpendicular to the specified **Direction**.

[Inflection/Angle
Example](inflection_angle-example.htm "Inflection/Angle Example"){#h367927
.jumptemplate target="_self"}

[Inflection/Angle
Troubleshooting](inflection_angle-errors.htm "Inflection/Angle Troubleshooting"){#h367928
.jumptemplate target="_self"}
