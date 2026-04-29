#### Insolation {#t367300 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Insolation.**

The **Insolation** command takes as input a continuous surface grid
layer, such as a Digital Elevation Model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}), and using time and date information, creates a grid
layer representing the amount of sunlight (in Watts/m^2^) falling on
that surface at that time, under cloudless conditions.

### Inputs {#inputs .heading3}

The input **Surface layer** for the **Insolation** command must be a
Digital Elevation Model ([DEM](glossary.htm#o368989 "DEM"){#h370984_2
.jumptemplate target="_self"}) or other terrain model which represents
the surface of the Earth. The command is not applicable to other planets
or celestial bodies.

### Details {#details .heading3}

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
using the drop-down list. When the selected time zone is one that
supports Daylight Savings Time, the **Daylight Savings Time On** check
box becomes available. Check this option if the **Local Time** entered
is according to Daylight Savings Time. Because the dates on which
Daylight Savings Time is started and stopped vary considerably from
place to place, there is no error checking for this option, making it
possible to select it for an inappropriate date. The user must be aware
of the time conventions that are applicable for the locale of the
**Source layer**.

Once the date and time information is entered, the UTC (Universal
Coordinated Time) date and time are displayed for reference.

### Results {#results .heading3}

The cell values of the **Result layer** give the insolation for each
cell expressed as Watts per meter square. Values are rounded to two
decimal places.

When the time and date information input to the **Insolation** command
are such that the sun would be below the horizon, the **Result layer**
is a layer of cells with value \"0,\" indicating no solar input.

A fixed color sequence is applied to the **Result layer** so that visual
comparisons can be made from one layer to the next. 0.0W/m^2^ will
always be 100% black and 1366.1W/m^2^ will always be 100% white. Values
between these two extremes will always be colored with a consistant grey
tone.

[Insolation
Example](insolation-example.htm "Insolation Example"){#h367932
.jumptemplate target="_self"}
