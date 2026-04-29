##### InputIntensityFieldName Property (MFODensityInterpolation - Keigan Grid) {#t382294 .heading5}

The InputIntensityFieldName property specifies the name of the GField in
the InputRecordset which contains the  intensity value.

## Syntax {#p35332656 .heading2 fragmentid="5002"}

`object.InputIntensityFieldName`{.monospace}

## Elements {#p35332658 .heading2 fragmentid="321635"}

**object**

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35332661 .heading2 fragmentid="417352"}

Read-Write, String

## Remarks {#p35332663 .heading2 fragmentid="146480"}

The InputIntensityFieldName property accepts only attributes names that
have a data type of numeric. This property allows the user to select an
Intensity value for the Point feature. For example, if the
InputRecordset contains earthquake locations, then the Intensity
attribute drop-down list could be used to set a magnitude value to each
location.  Or if the InputRecordset contains bore hole samples, then the
Intensity attribute drop-down list could be used to set a Magnesium
level to each location.

![](17665.gif){#f17665 .embeddedgiffiletemplate height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} Negative values are
excluded from the calculation (i.e. given a weight of 0) as these values
can de-normalize the resulting surface making a probability surface
impossible.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
