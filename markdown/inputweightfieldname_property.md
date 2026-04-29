##### InputWeightFieldName Property (MFODensityInterpolation - Keigan Grid) {#t382295 .heading5}

The InputWeightFieldName property specifies the name of the GField in
the inputRecordset which contains the weight value.

## Syntax {#p35332676 .heading2 fragmentid="5002"}

`object.InputWeightFieldName`{.monospace}

## Elements {#p35332678 .heading2 fragmentid="321635"}

*object*

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35332681 .heading2 fragmentid="417352"}

Read-Write, String

## Remarks {#p35332683 .heading2 fragmentid="146480"}

The InputWeightFieldName property accepts only names that have a data
type of numeric. This property the user to select an attribute contains
the Weight value for the Point feature. This value works in unison with
the Intensity attribute value. For example, if the InputRecordset
contains crime locations and the Intensity attribute contains the number
of crimes at a location, a Weight attribute could be used to assign a
higher weight to the crimes that take place in a specific part of town
(i.e. downtown incidents could be assigned a weight of two thereby
doubling its intensity at these locations).

![](17665.gif){#f17665 .embeddedgiffiletemplate height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} Negative values are
excluded from the calculation (i.e. given a weight of 0) as these values
can de-normalize the resulting surface making a probability surface
impossible.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
