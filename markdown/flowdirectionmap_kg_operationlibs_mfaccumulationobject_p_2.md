##### FlowDirectionMap Property (MFStream - Keigan Grid) {#t382518 .heading5}

The FlowDirectionMap property identifies the input map of flow direction
values, such as that produced by the FlowDirection operation. In such a
map, the cell values indicate the direction that run-off would flow over
the plot of land represented by that cell.

Valid values for a flow direction map are:

- [1 - Eastward flow]{#p35353103}
- [2 - Southeastward flow]{#p35353104}
- [4 - Southward flow]{#p35353105}
- [8 - Southwestward flow]{#p35353106}
- [16 - Westward flow]{#p35353107}
- [32 - Northwestward flow]{#p35353108}
- [64 - Northward flow]{#p35353109}
- [128 - Northeastward flow]{#p35353110}

### Syntax {#p35353111 .heading3 fragmentid="5002"}

`object.FlowDirectionMap`{.monospace}

### Elements {#p35353113 .heading3 fragmentid="321635"}

*object*

Required. The
[MFStream](mfstream.htm "MFStream Object (Keigan Grid)"){#h384959
.jumptemplate target="_self"} object.

### DataType {#p35353116 .heading3 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

### Remarks {#p35353118 .heading3 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
