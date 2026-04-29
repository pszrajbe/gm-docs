### MFFlowDirection Object (Keigan Grid) {#t382108 .heading3}

The FlowDirection operation was developed as part of a collection of
operations used for hydrological analysis. It uses as input a map of
continuous data values such as a digital elevation model (DEM) and
creates an output map in which each cell value represents the direction
runoff would flow over the terrain represented by the cell.

For each cell, the slope of the line segment connecting the center of
the cell with the centers of the eight adjacent cells is computed,
taking both horizontal and vertical distance into consideration. The
horizontal distance between the cell center and the centers of the four
directly adjacent cells is equal to the cell resolution. The horizontal
distance between the cell center the centers of the four diagonally
adjacent cells is equal to the square root of two times the cell
resolution.

Runoff is assumed to flow in the direction of the steepest downhill
slope. \"Ties\" are allowed \-- that is, runoff can flow in more than
one direction

Output map cell values indicate flow direction:

- [1 - Eastward flow]{#p35305100}
- [2 - Southeastward flow]{#p35305101}
- [4 - Southward flow]{#p35305102}
- [8 - Southwestward flow]{#p35305103}
- [16 - Westward flow]{#p35305104}
- [32 - Northwestward flow]{#p35305105}
- [64 - Northward flow]{#p35305106}
- [128 - Northeastward flow]{#p35305107}

If runoff is determined to flow in more than one direction, the cell
value is the sum of the values corresponding to those directions. For
example, if runoff is determined to flow both to the west and the
southwest, the cell would be assigned a value of 16 + 8 = 24.

## Properties {#p35305109 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mfflowdirectionobject_p.htm "ProgressIndicator Property (MFFlowDirection - Keigan Grid)"){#h385253
  .jumptemplate target="_self"}]{#p35305110}
- [[ResultMap](resultmap_kg_operationlibs_mfflowdirectionobject_p.htm "ResultMap Property (MFFlowDirection - Keigan Grid)"){#h385254
  .jumptemplate target="_self"}]{#p35305111}
- [[SourceMap](sourcemap_kg_operationlibs_mfflowdirectionobject_p.htm "SourceMap Property (MFFlowDirection - Keigan Grid)"){#h385255
  .jumptemplate target="_self"}]{#p35305112}

The properties of the MFFlowDirection object supply the following
information and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35305114}
- [Define the output map.]{#p35305115}
- [Specify the input map.]{#p35305116}

## Methods {#p35305117 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfflowdirectionobject_m.htm "Execute Method (MFFlowDirection - Keigan Grid)"){#h385256
  .jumptemplate target="_self"}]{#p35305118}

The Execute method results in a new map created according to the
properties of the MFFlowDirection object.

## Remarks {#p35305120 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
