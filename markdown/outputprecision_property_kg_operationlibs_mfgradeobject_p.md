##### OutputPrecision Property (MFGrade - Keigan Grid) {#t382137 .heading5}

The OutputPrecision property specifies the precision of the Grade
result. The units property of the MFDistance object  must be mfNone.

## Syntax {#p35309941 .heading2 fragmentid="5002"}

`object.OutputPrecision`{.monospace}

## Elements {#p35309943 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGrade](mfgrade.htm "MFGrade Object (Keigan Grid)"){#h384921
.jumptemplate target="_self"} object.

## DataType {#p35309946 .heading2 fragmentid="417352"}

[MFDistance](mfdistance.htm "MFDistance Object (Keigan Grid)"){#h382980
.jumptemplate target="_self"}, read-write

## Remarks {#p35309948 .heading2 fragmentid="146480"}

The result of each calculation will be rounded.  The formula for
rounding is:

![](385297.gif){#f385297 .embeddedgiffiletemplate height="23"
width="150" vspace="0" hspace="0" align="bottom" border="0"}

Where:

`g`{.monospace} is the result of the Grade calculation

`p`{.monospace} is the output precision

The default value is 1 for the MFDistance.Magnitude and mfNone for
MFDistance.Units.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
