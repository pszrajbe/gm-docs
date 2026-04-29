#### Grade {#t367292 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Grade.**

The **Grade** command analyzes a **Source layer** of continuous data,
such as a [DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}, and returns a **Result layer** of slope values.

### Inputs {#inputs .heading3}

**Grade** takes a **Source layer** of continuous data. **Source layers**
may contain either
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data values.

When the available data is either non-continuous or incomplete, one of
[interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} commands can be used to create a
continuous surface layer to use as input for **Grade**.
**[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}** is recommended for point data, and
**[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"}**
for contour or incomplete data.

### Results {#results .heading3}

**Grade** generates a **Result layer** in which each cell value
represents either the average or maximum gradient of that cell. No
indication of slope direction is given. To determine slope aspect
(direction), use the **[Aspect](aspect-details.htm "Aspect"){#h367578
.jumptemplate target="_self"}** command.

The user can select **Return: Percent Slope** or **Return: Degrees** to
specify how the **Result layer** values will be expressed. When
**Percent slope** is chosen, flat areas are 0%, a 45° slope is 100%, and
a 90° slope (straight up) is positive infinity percent. It is
recommended that the result layer name is changed to reflect the options
specified. For example, if the **Degrees** and **Maximum** parameters
are selected, the result layer might be named \"Maximum Grade in
Degrees\". If the layer has been created without a logical name, the
selected parameters can be determined from the
[History](history-details.htm "History"){#h367438 .jumptemplate
target="_self"} window.

The **Percent Slope** always contains fixed-point data values; **Degrees
Slope** always contains floating-point data values.

### Details {#details .heading3}

The user can select **Average slope**, **Horn slope**, or **Maximum
slope** results, expressed as percents or degrees.

When the **Average slope** option is selected, **Grade** determines
gradient by calculating the average slopes of the lines that run from
north to south and diagonally through the center cell. It then
calculates average slopes for the lines that run from east to west cells
and diagonally through the cell center.

![](o367910.png){#f367910 .hgdalloutputslinkedgeomediatemplate
height="171" width="386" vspace="0" hspace="0" align="bottom"
border="0"}

The two averages are squared and added together. The square root of this
result is multiplied by 100, yielding the average grade (intersection of
the north-south plane with the east-west plane) of the cell:

![](o367911.png){#f367911 .hgdalloutputslinkedgeomediatemplate
height="43" width="170" vspace="0" hspace="0" align="bottom" border="0"}

If the **Horn slope** option is selected, the result value is a
third-order finite difference approach that makes use of weighted
coefficients for the nearer elevation values. These weightings are
proportional to the reciprocal of the square of the distance from the
kernel centre. Horn's approach (like Average Slope and Maximum Slope)
takes into account the eight closest cells surrounding the point of
analysis by passing a three-by-three window over the grid (i.e., the
center cell is subject to the algorithm, with the surrounding cells
providing the coefficients for the calculation).

Specifically, with the Horn method, the weighted coefficients differ
depending on their spatial relationship to the subject cell. The Horn
method for calculating slope can be described as follows:

East-West gradient:

![](o367912.png){#f367912 .hgdalloutputslinkedgeomediatemplate
height="41" width="589" vspace="0" hspace="0" align="bottom" border="0"}

North-South gradient:

![](o367913.png){#f367913 .hgdalloutputslinkedgeomediatemplate
height="36" width="584" vspace="0" hspace="0" align="bottom" border="0"}

Where: Z is the subject pixel; i describes the row index; and j
describes the columns index (for example, see below):

![](o367914.png){#f367914 .hgdalloutputslinkedgeomediatemplate
height="97" width="329" vspace="0" hspace="0" align="bottom" border="0"}

![](o367915.png){#f367915 .hgdalloutputslinkedgeomediatemplate
height="11" width="8" vspace="0" hspace="0" align="bottom" border="0"}X
and ![](o367915.png){#f367915_1 .hgdalloutputslinkedgeomediatemplate
height="11" width="8" vspace="0" hspace="0" align="bottom" border="0"}Y
describe the X and Y distances that make up the cell.  In Grid Analysis,
cells are square and therefore the X and Y lengths are always equal. The
slope is defined as:

Slope = ![](o367916.png){#f367916 .hgdalloutputslinkedgeomediatemplate
height="28" width="219" vspace="0" hspace="0" align="bottom" border="0"}

With this in mind, the following example is provided:

![](o367917.png){#f367917 .hgdalloutputslinkedgeomediatemplate
height="94" width="95" vspace="0" hspace="0" align="bottom" border="0"}

The cell for which slope is being estimated is Z, the elevation of the
surrounding cells are given in meters and the cell resolution is 30m

+-----------------------------------+-----------------------------------+
| East-West =                       | \[(167 + 2\*169 + 167) -- (178 +  |
|                                   | 2\*175 + 174)\] / (8\*30)\        |
|                                   | = - 0.125                         |
+-----------------------------------+-----------------------------------+
| North-South =                     | \[(167 + 2\*175 + 178) -- (167 +  |
|                                   | 2\*170 + 174)\] / (8\*30)\        |
|                                   | = 0.058                           |
+-----------------------------------+-----------------------------------+
| Slope (S) =                       | v \[(-0.125)2 + (0.058)2\]\       |
|                                   | = 0.223                           |
+-----------------------------------+-----------------------------------+
| \% Slope =                        | S \* 100\                         |
|                                   | = 22.3 (Grid Analysis Percent     |
|                                   | Slope Calculation)                |
+-----------------------------------+-----------------------------------+
| Degrees =                         | (Arctan S) \* (180 / PI)\         |
|                                   | = 12.50 (Grid Analysis Degrees    |
|                                   | Calculation)                      |
+-----------------------------------+-----------------------------------+

If the **Maximum slope** option is selected, the result value is the
maximum of the eight slopes:

![](o367918.png){#f367918 .hgdalloutputslinkedgeomediatemplate
height="146" width="131" vspace="0" hspace="0" align="bottom"
border="0"}

[Grade Example](grade-example.htm "Grade Example"){#h367919
.jumptemplate target="_self"}

[Grade
Troubleshooting](grade-errors.htm "Grade Troubleshooting"){#h367920
.jumptemplate target="_self"}

[Output Precision Text
Box](grade-details.htm#o370840 "Output Precision Text Box"){#h370842
.jumptemplate target="_self"}

[]{#o370840}

##### Output Precision Text Box {#t370840 .heading5}

The **Output precision** text box allows the user to specify a preferred
precision for the gradient calculations and output values.  The default
**Output precision** value is 1.0. This value was chosen as when it is
used to calculate **Percent Slope**, the result values will match
previous versions of the **Grade** command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This text box accepts only
numerical values that are positive and when a whole number is specified,
the output map is of type Fixed.  See the [Output
precision](outputprecision.htm "Output Precision"){#h367534
.jumptemplate target="_self"} table for more information.

[Grade](grade-details.htm "Grade"){#h367577 .jumptemplate
target="_self"}
