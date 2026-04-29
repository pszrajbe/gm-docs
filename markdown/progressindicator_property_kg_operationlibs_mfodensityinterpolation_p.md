##### ProgressIndicator Property (MFODensityInterpolation - Keigan Grid) {#t382301 .heading5}

The ProgressIndicator property allows the user to display progress of
the interpolation in the client side GUI by providing a reference to a
call back object..

## Syntax {#p35333264 .heading2 fragmentid="5002"}

`object.ProgressIndicator`{.monospace}

## Elements {#p35333266 .heading2 fragmentid="321635"}

*object*

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35333269 .heading2 fragmentid="417352"}

Read-Write, MFProgressIndicator

## Remarks {#p35333271 .heading2 fragmentid="146480"}

The client object should inherit and implement IMFProgressIndicator to
make use of this functionality.  The implementation of this object
determines how and where to display the progress.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
