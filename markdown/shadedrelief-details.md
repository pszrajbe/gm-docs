#### Shaded Relief {#t367369 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Visualization \>
Shaded Relief.**

The **Shaded Relief** command creates a shaded relief model from a
continuous surface grid layer, such as a Digital Elevation Model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}). Shaded relief models can provide dramatic views of
surface features and are used primarily for visualization and
communication.

The command is organized into three tabs, each providing a different
analytic process and set of inputs:

- The **Illumination** tab requires the user to input the azimuth and
  elevation of a point-source illumination.
- The **Date & Time** tab uses the layer\'s geographic coordinate system
  information, and user-input date and time, to compute the sunlight
  that would fall on the surface on a cloudless day.
- The **Smoothed** tab applies a Low-Pass filter with user-input azimuth
  of illumination.

While the **Date & Time** tab produces a **Result layer** based on
physically possible natural lighting geometry, the **Illumination** and
**Smoothed** tabs allow the user to create \"artificially lighted\"
images.

### Inputs {#inputs .heading3}

**Shaded Relief** requires a single **Source layer** of either
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} values. The Source layer must depict a
continuous surface. DEMs are frequently used as input, but the command
is also applicable to surface layers that are the result of analysis,
such as occurrence density surfaces.

### Details {#details .heading3}

Two thumbnail windows are positioned below the tabs frame. A thumbnail
of the **Source layer** is displayed in the left window. When **Show**
is clicked, a preview of the shaded relief view of the same area is
shown in the right window. The **Source map** thumbnail can be panned.
When this is done, the shaded relief **Preview** is panned
simultaneously.

**Illumination tab**

The Illumination tab requires two input parameters: **Azimuth of
Illumination** and **Elevation of Illumination**.

  ----------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ![](o368202.png){#f368202 .hgdalloutputslinkedgeomediatemplate height="75" width="212" vspace="0" hspace="0" align="bottom" border="0"}   **Azimuth of Illumination** is the apparent position, measured in degrees, of the point-source illuminating the layer. The small orange globe indicates the approximate azimuth of the light source by its position on the circle.
  ----------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Click on the circle to set the **Azimuth** to one of the eight cardinal
directions: North (0°), Northeast (45°), East (90°), Southeast (135°),
South (180°), Southwest (225°), West (270°), or Northwest (315°).
**Azimuth** can also be set by typing a floating point value between
0.000 and 359.999 in the field.

The default value for the **Azimuth of Illumination** is 315° (light
coming from the Northwest).

  ----------------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------
  ![](o368203.png){#f368203 .hgdalloutputslinkedgeomediatemplate height="80" width="208" vspace="0" hspace="0" align="bottom" border="0"}   **Elevation of Illumination** is the height above the horizon of the light source, measured in degrees.
  ----------------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------

Click on the arc to set the **Elevation** to a value between 0 and 90
degrees that is a multiple of 15 (i.e., 0, 15, 30, 45\...) **Elevation**
can also be set by typing a floating point value between 0.000 and
90.000 in the field. The default value for the **Elevation of
Illumination** is 45°.

The **Illumination tab** controls can produce lighting effects that
either mimic natural lighting, or that are impossible in the natural
world.

The default illumination angle produces a \"standard\" shaded relief
model effect.

**Time & Date tab**

The **Time & Date** tab creates a shaded relief model based on solar
input for the locale of the layer, at a specified time and date. This
tab uses the same process as the
**[Insolation](insolation-details.htm "Insolation"){#h367946
.jumptemplate target="_self"}** command.

Assuming a cloudless sky, the amount of sunlight falling on a surface is
dependent on terrain, geographic location, date, and time. Terrain and
location are defined by the grid layer and its coordinate system; date
and time must be input by the user.

The **Date** can be entered either by typing the desired date in
DD/MM/YYYY format, or by clicking the arrow beside the **Date** field,
and choosing from the calendar pop-up.

**Local Time** is expressed using the 24-hour clock: HH:MM:SS. Times can
be typed in the field, or the default time can be incremented or
decremented using the field\'s up or down arrows.

The **Time Zone** for the location of the **Source layer** is entered
using the drop-down list. Each Time Zone is identified by the number of
hours it differs from Greenwich Mean Time (GMT) as well as by its name.

When the selected time zone is one that supports Daylight Savings Time,
the **Daylight Savings Time On** check box becomes available. Check this
option if the **Local Time** entered is according to Daylight Savings
Time. Because the dates on which Daylight Savings Time is effective vary
considerably from place to place, there is no error checking for this
option, making it possible to select it for an inappropriate date. The
user must be aware of the time conventions that are applicable for the
locale of the **Source layer**.

Once the date and time information is entered, the UTC (Universal
Coordinated Time) date and time are displayed for reference.

The results produced by the **Time & Date** tab mimic those of the
natural world.

**Smoothed tab**

The **Smoothed** tab creates a shaded relief view using an image
processing technique that applies a low-pass filter with a moving
\"kernel\" to smooth the data and remove anomalies.

The **Degree of smoothness** option determines the size of the the
filtering kernel used to create the shaded relief layer. The larger the
kernel, the more smoothing that takes place. Smoothing a layer removes
anomalous changes, but, depending on the characteristics of the surface,
can also obscure detail.

The **Location of the sun** option sets the apparent position of the
bright light providing the \"shade\" of the shaded relief view. Clicking
on the circle set this location to one of the eight cardinal directions
(N, NE, E, SE, S, SW, W, NW). The default location is northwest.

The **Smoothed** tab can produce shaded relief effects that are not
possible in the natural world.

### Results {#results .heading3}

The **Result layer**, for all three tabs, has the appearance of a
three-dimensional terrain model, with a strong light shining across it.

Shaded relief layers are useful for visualization and to provide
context. They can also be used to help interpret the results of some
types of grid analysis. None of the methods simulate the casting of
shadows.

[Shaded Relief
Example](shadedrelief-example.htm "Shaded Relief Example"){#h368204
.jumptemplate target="_self"}
