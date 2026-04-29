##### Idle Method (MFMapView - Keigan Grid) {#t381801 .heading5}

The Idle method passes a slice of processing time to the
[MFMapView](mfmapviewlibrary.htm "MFMapView Library Overview (Keigan Grid)"){#h383507
.jumptemplate target="_self"} control so that it can maintain any
animation-type elements, such as the cell selection marquee. A timer
control should be used to call this method approximetely once every 16
milliseconds.

The Idle method returns a [![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} flag; when the flag is \"True,\"
animation has occurred.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Syntax {#p35257705 .heading2 fragmentid="5002"}

`object.Idle`{.monospace}

## Elements {#p35257707 .heading2 fragmentid="321635"}

*object*

Required. The
[MFMapView](mfmapview.htm "MFMapView Object (Keigan Grid)"){#h384640
.jumptemplate target="_self"} object.

## Remarks {#p35257710 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
