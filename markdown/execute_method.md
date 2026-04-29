##### Execute Method (MFInterpolateTriangulation - Keigan Grid) {#t382217 .heading5}

The Execute method starts validation and processing. If any property
values are invalid, the method will throw and exception. The following
validation is performed:

1.  [The SourceFeatures list must contain one or more
    SourceFeatures.]{#p35319929}
2.  [CircularTolerance must be greater than zero.]{#p35319930}
3.  [MaximumEdgeLength must be greater than zero.]{#p35319931}

## Syntax {#p35319932 .heading2 fragmentid="5002"}

`object.Execute`{.monospace}

## Elements {#p35319934 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolateTriangulation](mfinterpolatetriangulation_object.htm "MFInterpolateTriangulation Object (Keigan Grid)"){#h383673
.jumptemplate target="_self"} object

## Remarks {#p35319937 .heading2 fragmentid="146480"}

There are four phases in the processing. Each is a part of the
processing needed to produce the MFMap, which is accessed through the
ResultMap property after the Execute method completes. The phases are:
 process geometries, create triangulation model, create in-memory mask
map (optional), and sample model.

In the first phase, the geometries are used to create the triangulation
model based on their geomorphic type. The record sets are processed in
the order stored in the SourceFeatures property. The geometry's points
are added in the same order they are stored in the record sets. The
order matters, because points that are closer than the CircularTolerance
to another point are discarded.

In the second phase, a surface is created by forming triangles. The
surface is formed based on the SourceFeature.GeomorphicType and maximum
edge length.

In the third phase, the input mask map is retrieved.  Cells that are not
inside the mask will be given a value of VOID in the MFMap accessed by
the ResultMap property.

In the final phase, the model is sampled to create the MFMap for the
ResultMap property. The model is sampled at each grid cell center
location to get the value for the grid cell.  If a mask map is used,
only non-void cells within the mask map determine where sampling takes
place.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
