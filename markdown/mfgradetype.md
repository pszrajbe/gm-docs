##### MFGradeType Enumeration (Keigan Grid) {#t382131 .heading5}

The
[GradeType](gradetype.htm "GradeType Property (MFGrade - Keigan Grid)"){#h385030
.jumptemplate target="_self"} property of the
[MFGrade](mfgrade.htm "MFGrade Object (Keigan Grid)"){#h384921
.jumptemplate target="_self"} object is of type MFGradeType. It
specifies whether the output values are average, horn, or maximum,
gradients.

Gradient is expressed as a percentage, and defined as slope times 100.
The gradient between two cells is:

![](385278.gif){#f385278 .embeddedgiffiletemplate height="33"
width="263" vspace="0" hspace="0" align="bottom" border="0"}

where distance is measured in cell resolution units.

*mfAverageSlope*

The value for each cell of the output map is the average gradient within
the 9-cell window centered on the corresponding cell of the input map.\
\
The slopes between the center cell and the cells directly to the North,
the South, and diagonally adjacent are computed and averaged. The slopes
between the center cell and the cells directly to the East, the West and
diagonally adjacent are also computed and averaged. The two averages are
squared and summed; the average gradient is the square root of that sum,
multiplied by 100:\
\
![](385285.gif){#f385285 .embeddedgiffiletemplate height="178"
width="330" vspace="0" hspace="0" align="bottom" border="0"}

*mfHornSlope*

The HornSlope property of the
[MFGrade](mfgrade.htm "MFGrade Object (Keigan Grid)"){#h384921_2
.jumptemplate target="_self"} object is of type MFGradeType.  The
formula for calculating slope using the Horn method is:

East-West gradient:

![](385286.gif){#f385286 .embeddedgiffiletemplate height="32"
width="657" vspace="0" hspace="0" align="bottom" border="0"}

North-South gradient:

![](385287.gif){#f385287 .embeddedgiffiletemplate height="32"
width="655" vspace="0" hspace="0" align="bottom" border="0"}

Percent Slope = ![](385288.gif){#f385288 .embeddedgiffiletemplate
height="22" width="186" vspace="0" hspace="0" align="bottom" border="0"}

Where:

Z is the subject pixel.

i describes the row index.

j describes the column index.

![](385289.gif){#f385289 .embeddedgiffiletemplate height="11" width="9"
vspace="0" hspace="0" align="bottom" border="0"}X is the X cell
resolution.

![](385290.gif){#f385290 .embeddedgiffiletemplate height="11" width="9"
vspace="0" hspace="0" align="bottom" border="0"}Y is the Y cell
resolution.

*mfMaximumSlope*

The value for each cell of the output map is the maximum gradient within
the 9-cell window centered on the corresponding cell of the input map.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
