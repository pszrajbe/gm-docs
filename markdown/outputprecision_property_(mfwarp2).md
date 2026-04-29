##### OutputPrecision Property (MFWarp2 - Keigan Grid) {#t382583 .heading5}

The OutputPrecision property specifies the precision of the warp result
when a Bilinear or Bicubic interpolation type is selected and when
interpolating data values.  If an output precision is set when using
nearest neighbor interpolation or preserving only color, the
OutputPrecision value will be ignored.  The units property of the
MFDistance object must be mfNone.

## Syntax {#p35369536 .heading2 fragmentid="5002"}

`object.OutputPrecision`{.monospace}

## Elements {#p35369538 .heading2 fragmentid="321635"}

*object*

Required. The
[MFWarp2](mfwarp2.htm "MFWarp2 Object (Keigan Grid)"){#h384940
.jumptemplate target="_self"} object.

## DataType {#p35369541 .heading2 fragmentid="417352"}

[MFDistance](mfdistance.htm "MFDistance Object (Keigan Grid)"){#h382980
.jumptemplate target="_self"}, read-write

## Remarks {#p35369543 .heading2 fragmentid="146480"}

The result of each calculation will be rounded.  The formula for
rounding is:

![](385970.gif){#f385970 .embeddedgiffiletemplate height="22"
width="150" vspace="0" hspace="0" align="bottom" border="0"}

Where

g is the result of the interpolated value\
p is the output precision

The default value is 0.000001 for the MFDistance.  Magnitude and mfNone
for MFDistance.Units.  The default value will make MFOWarp2 act as it
did, by default, before this enhancement.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
