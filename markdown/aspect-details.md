#### Aspect {#t367269 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Aspect**.

The **Aspect** command is performed on a **Source layer** of continuous
surface elevation data, such as a Digital Elevation Model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}). It generates a **Result layer** in which the value of
each cell represents surface orientation.

### Inputs {#inputs .heading3}

Elevation data is used to determine the direction the surface is facing
by calculating the elevation of each cell relative to its neighbors.
**Source layers** may contain either
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or floating-[point
data](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} values.

### Results {#results .heading3}

**Aspect** produces a **Result layer** in which the value of each cell
specifies the surface orientation of that cell. The **Result layer** is
always of type fixed-point.

### Details {#details .heading3}

**Aspect** offers two output options: cardinal directions and degrees.
When the **Output: Cardinal directions** option is selected, the surface
orientation of each cell is expressed as a number from \"1\" to \"255\"
representing the cardinal compass points (64=N, 128=NE, 1=E, 2=SE, 4=S,
8=SW, 16=W, 32=NW, 255=flat). When the **Output: Degrees** option is
selected, the surface orientation of each cell is expressed in degrees
clockwise from north (1° to 360°; flat areas are coded as 361°).

![](o367862.png){#f367862 .hgdalloutputslinkedgeomediatemplate
height="141" width="264" vspace="0" hspace="0" align="bottom"
border="0"}

[Aspect Example](aspect-example.htm "Aspect Example"){#h367863
.jumptemplate target="_self"}
