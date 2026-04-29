##### ResultMap Property (MFFlowDirection - Keigan Grid) {#t382113 .heading5}

The ResultMap property defines the output map of flow direction values.
Values have the following meanings:

- [1 - Eastward flow]{#p35305911}
- [2 - Southeastward flow]{#p35305912}
- [4 - Southward flow]{#p35305913}
- [8 - Southwestward flow]{#p35305914}
- [16 - Westward flow]{#p35305915}
- [32 - Northwestward flow]{#p35305916}
- [64 - Northward flow]{#p35305917}
- [128 - Northeastward flow]{#p35305918}

If runoff is determined to flow in more than one direction, the cell
value is the sum of those values. For example, if runoff is determined
to flow both to the north and the northeast, the cell is assigned a
value 64 + 128 = 192.

## Syntax {#p35305920 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35305922 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFlowDirection](mfflowdirection.htm "MFFlowDirection Object (Keigan Grid)"){#h384816
.jumptemplate target="_self"} object.

## DataType {#p35305925 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35305927 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
