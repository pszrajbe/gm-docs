##### KernelMap Property (MFFilter - Keigan Grid) {#t382056 .heading5}

The KernelMap property defines the dimensions and values of a custom
convolving kernel used by the filtering algorithm. Image processing
filters compute a new value for a map cell based on the values of cells
within a defined neighborhood around that cell. A kernel defines the
neighborhood and the computational weights assigned to the values of
cells in that neighborhood.

When the KernelMap property is not defined, default kernels are used.
The default kernels supplied for the Chavez, Low Pass, Laplacian Type 1,
and Laplacian Type 2 filters are the standard ones for those filters.

If the KernelMap property is used with the Sobel, DiagonalDiff,
HorizontalDiff, or VerticalDiff filters, an error will result.

## Syntax {#p35303289 .heading2 fragmentid="5002"}

`object.KernelMap`{.monospace}

## Elements {#p35303291 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFilter](mffilter.htm "MFFilter Object (Keigan Grid)"){#h384920
.jumptemplate target="_self"} object.

## DataType {#p35303294 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35303296 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
