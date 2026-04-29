## Operations Library Overview (Keigan Grid) {#t381900 .heading2}

The Operations libraries contain the objects used to perform analysis on
raster maps. The raster analysis operations can be organized into five
categories.

**Overlay** operations involve the covering or interaction of two or
more raster maps. Overlay operations are:

- [[MFCombine](mfcombine.htm "MFCombine Object (Keigan Grid)"){#h384910
  .jumptemplate target="_self"}: creates a complete cross-tabulation of
  the themes of two or more input layers. Output cell values represent
  unique combinations of the input layer cell values.]{#p35451168}
- [[MFCover](mfcover.htm "MFCover Object (Keigan Grid)"){#h384911
  .jumptemplate target="_self"}: creates a new layer by effectively
  overlaying two or more layers. The output layer dimensions can be
  specified as either the intersection of layers or the union of the
  layers.]{#p35451169}
- [[MFCross](mfcross.htm "MFCross Object (Keigan Grid)"){#h384912
  .jumptemplate target="_self"}: creates a map layer in which cell
  values are assigned based on unique combinations of values in the
  input maps.]{#p35451170}
- [[MFMerge](mfmerge.htm "MFMerge Object (Keigan Grid)"){#h384913
  .jumptemplate target="_self"}: creates a color composite image from
  remotely sensed images.]{#p35451171}

**Neighborhood** operations assign a value to each cell of the output
layer based on the values of cells in the neighborhood surrounding that
cell in the input layer. Neighborhood operations are:

- [[MFAccumulation](mfaccumulation.htm "MFAccumulation Object (Keigan Grid)"){#h384914
  .jumptemplate target="_self"}: identifies and counts, for each cell in
  the input map of flow directions, all cells that contribute flow to
  that cell.]{#p35451173}
- [[MFClump](mfclump.htm "MFClump Object (Keigan Grid)"){#h384915
  .jumptemplate target="_self"}: identifies \"clumps\" of cells that
  have the same value and that are geographically
  connected.]{#p35451174}
- [[MFDrain](mfdrain.htm "MFDrain Object (Keigan Grid)"){#h384916
  .jumptemplate target="_self"}: creates a layer showing drainage paths,
  given an input layer of elevation data and precipitation values over
  that area.]{#p35451175}
- [[MFFence](mffence.htm "MFFence Object (Keigan Grid)"){#h384917
  .jumptemplate target="_self"}: creates a layer made up of Thiessen
  polygons around sparse data points.]{#p35451176}
- [[MFFillDEM](mffilldem.htm "MFFillDEM Object (Keigan Grid)"){#h384918
  .jumptemplate target="_self"}: using an input layer of surface values,
  such as a DEM, produces a layer representing a smoothed surface, with
  depressions filled in.]{#p35451177}
- [[MFFillSinks](mffillsinks.htm "MFFillSinks Object (Keigan Grid)"){#h384919
  .jumptemplate target="_self"}: using an input layer of surface values,
  such as a DEM, produces a layer with all single-cell pits \"filled
  in.\"]{#p35451178}
- [[MFFilter](mffilter.htm "MFFilter Object (Keigan Grid)"){#h384920
  .jumptemplate target="_self"}: applies an image processing filtering
  algorithm to an input layer of continuous data.]{#p35451179}
- [[MFGrade](mfgrade.htm "MFGrade Object (Keigan Grid)"){#h384921
  .jumptemplate target="_self"}: creates a layer in which the values are
  rates of change.]{#p35451180}
- [[MFIncrementalArea](mfincrementalarea.htm "MFIncrementalArea Object (Keigan Grid)"){#h384922
  .jumptemplate target="_self"}: produces a layer where cell values are
  cell areas based on sub-cell partitioning.]{#p35451181}
- [[MFIncrementalFrontage](mfincrementalfrontage.htm "MFIncrementalFrontage Object (Keigan Grid)"){#h384923
  .jumptemplate target="_self"}: creates a layer where cell values are
  the linear measurement contributed to the area perimeter by that cell,
  based on partitioning.]{#p35451182}
- [[MFIncrementalLength](mfincrementallength.htm "MFIncrementalLength Object (Keigan Grid)"){#h384924
  .jumptemplate target="_self"}: creates an output layer in which cell
  values are the length of the cell, based on the linkage scheme and,
  optionally, on elevation data.]{#p35451183}
- [[MFIncrementalLinkage](mfincrementallinkage.htm "MFIncrementalLinkage Object (Keigan Grid)"){#h384925
  .jumptemplate target="_self"}: creates an output layer in which each
  cell has a value indicating the type of sub-cell linkage occurring
  there.]{#p35451184}
- [[MFIncrementalPartition](mfincrementalpartition.htm "MFIncrementalPartition Object (Keigan Grid)"){#h384926
  .jumptemplate target="_self"}: produces an output layer in which cell
  values represent different boundary configurations based on sub-cell
  partitioning.]{#p35451185}
- [[MFInterpolate](mfinterpolate.htm "MFInterpolate Object (Keigan Grid)"){#h384927
  .jumptemplate target="_self"}: creates a layer of interpolated data
  values from an input layer of sparse data.]{#p35451186}
- [[MFinterpolateIDW](mfinterpolateidw.htm "MFInterpolateIDW Object (Keigan Grid)"){#h384928
  .jumptemplate target="_self"}: creates a layer of interpolated data
  values from an input layer of sparse data.]{#p35451187}
- [[MFKrige](mfkrige.htm "MFKrige Object (Keigan Grid)"){#h384929
  .jumptemplate target="_self"}: uses a stochastic interpolation
  technique to estimate a continuous surface from point
  data.]{#p35451188}
- [[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
  .jumptemplate target="_self"}: uses a variety of kernel shapes (either
  un-weighted or weighted) to create a continuous surface from sparse
  data or discrete data points.]{#p35451189}
- [[MFOrient](mforient.htm "MFOrient Object (Keigan Grid)"){#h384931
  .jumptemplate target="_self"}: creates an output layer giving the
  slope orientation of the surface represented by the input
  layer.]{#p35451190}
- [[MFProfile](mfprofile.htm "MFProfile Object (Keigan Grid)"){#h384932
  .jumptemplate target="_self"}: creates an output layer in which the
  values represent the cross-sectional profile of the input layer
  surface.]{#p35451191}
- [[MFRadiate](mfradiate.htm "MFRadiate Object (Keigan Grid)"){#h384933
  .jumptemplate target="_self"}: creates a layer showing viewshed from
  specified viewing points.]{#p35451192}
- [[MFScan](mfscan.htm "MFScan Object (Keigan Grid)"){#h384934
  .jumptemplate target="_self"}: creates new layer of local summary
  statistics based on input layer data values in roving scan
  window.]{#p35451193}
- [[MFSlide](mfslide.htm "MFSlide Object (Keigan Grid)"){#h384935
  .jumptemplate target="_self"}: creates a layer showing a network with
  cell values indicating the steepest up- or downhill
  direction.]{#p35451194}
- [[MFSpline](mfspline.htm "MFSpline Object (Keigan Grid)"){#h384936
  .jumptemplate target="_self"}:creates a map representing a smooth
  surface (such as a digital elevation model) from contour input
  data.]{#p35451195}
- [[MFSpread](mfspread.htm "MFSpread Object (Keigan Grid)"){#h384937
  .jumptemplate target="_self"}: creates a new layer where cell values
  are distance (or cost associated with distance) between specified
  cells in the input layer.]{#p35451196}
- [[MFSuperSpread](mfsuperspread.htm "MFSuperSpread Object (Keigan Grid)"){#h384938
  .jumptemplate target="_self"}: creates an output map in which the cell
  values are distances, costs, or define network paths from locations
  specified by the input map.]{#p35451197}
- [[MFWarp](mfwarp.htm "MFWarp Object (Keigan Grid)"){#h384939
  .jumptemplate target="_self"}: creates new layer with data content of
  input layer redistributed to coordinates and layer geometry of
  reference layer]{#p35451198}
- [[MFWarp2](mfwarp2.htm "MFWarp2 Object (Keigan Grid)"){#h384940
  .jumptemplate target="_self"}: creates new layer with the data content
  of the input layer redistributed to specified geographic projection,
  cell resolution, and coordinates.]{#p35451199}

**Zonal** operations involve the manipulation of specific values or
zones of the input raster map. Zonal operations are:

- [[MFClassify](mfclassify.htm "MFClassify Object (Keigan Grid)"){#h384941
  .jumptemplate target="_self"}: creates a new layer by using a maximum
  likelihood classification algorithm to classify multi-spectral or
  multivariate data from one to five input layers, based on the class
  type and locations defined by a training layer.]{#p35451201}
- [[MFMeasure](mfmeasure.htm "MFMeasure Object (Keigan Grid)"){#h384942
  .jumptemplate target="_self"}: output layer values are the area of the
  corresponding input layer zones.]{#p35451202}
- [[MFRecode](mfrecode.htm "MFRecode Object (Keigan Grid)"){#h384943
  .jumptemplate target="_self"}: creates output layer by assigning new
  values to one or more ranges of values.]{#p35451203}
- [[MFScore](mfscore.htm "MFScore Object (Keigan Grid)"){#h384944
  .jumptemplate target="_self"}: creates layer of summary statistics
  based on values of data layer within zones defined by zone
  layer]{#p35451204}
- [[MFScoreReport](mfscorereport.htm "MFScoreReport Object (Keigan Grid)"){#h384945
  .jumptemplate target="_self"}: populates a database with summary
  statistics based on values of data layer within zones defined by zone
  layer.]{#p35451205}
- [[MFSlice](mfslice.htm "MFSlice Object (Keigan Grid)"){#h384946
  .jumptemplate target="_self"}:divides the map zones of the input layer
  into ranges of equal size and creates a layer in which each zone
  corresponds to one of the input layer ranges.]{#p35451206}
- [[MFTrace](mftrace.htm "MFTrace Object (Keigan Grid)"){#h384947
  .jumptemplate target="_self"}: creates new layer in which cell values
  give the perimeter of layer zone.]{#p35451207}

**Utility** operations perform non-analytical procedures on the input
raster map, such as dividing it into pieces, or changing scale. Utility
operations are:

- [[MFFlip](mfflip.htm "MFFlip Object (Keigan Grid)"){#h384948
  .jumptemplate target="_self"}: creates a new layer that mirrors the
  input layer in the horizontal, vertical, or both horizontal and
  vertical, directions]{#p35451209}
- [[MFRandom](mfrandom.htm "MFRandom Object (Keigan Grid)"){#h384949
  .jumptemplate target="_self"}: creates a layer of randomly sampled
  data points.]{#p35451210}
- [[MFRespace](mfrespace.htm "MFRespace Object (Keigan Grid)"){#h384950
  .jumptemplate target="_self"}: creates layer with same coverage,
  origin, and orientation as input layer, but different, specified, cell
  resolution]{#p35451211}
- [[MFReverse](mfreverse.htm "MFReverse Object (Keigan Grid)"){#h384951
  .jumptemplate target="_self"}: using a map of flow directions,
  produces a map of values indicating the directions from which runoff
  would flow into the area represented by the cell.]{#p35451212}
- [[MFRotate](mfrotate.htm "MFRotate Object (Keigan Grid)"){#h384952
  .jumptemplate target="_self"}: create a layer with the same coverage
  and cell resolution as the input layer, but with azimuth rotated a
  specified number of degrees.]{#p35451213}
- [[MFSample](mfsample.htm "MFSample Object (Keigan Grid)"){#h384953
  .jumptemplate target="_self"}: creates new layer with cell values a
  sampled subset of input layer]{#p35451214}
- [[MFSubscene](mfsubscene.htm "MFSubscene Object (Keigan Grid)"){#h384954
  .jumptemplate target="_self"}: creates output layer that is subarea of
  the input layer]{#p35451215}

**Hydrology** operations perform analysis of terrain related to the
accumulation and movement of water across surfaces.

- [[MFFindAmgiuousFlow](mffindambiguousflow.htm "MFFindAmbiguousFlow Object (Keigan Grid)"){#h384955
  .jumptemplate target="_self"}: uses as input a map of flow direction
  values and identifies cells that are, in flow terms,
  anomalous.]{#p35451217}
- [[MFFindArea](mffindarea.htm "MFFindArea Object (Keigan Grid)"){#h384956
  .jumptemplate target="_self"}: :finds the point along a stream at
  which the area of the upstream drainage basin most closely approaches,
  without exceeding, a user-defined threshold value.]{#p35451218}
- [[MFFindWatersheds](mffindwatersheds.htm "MFFindWatersheds Object (Keigan Grid)"){#h384957
  .jumptemplate target="_self"}: using as input a map of flow direction
  values, identifies the watersheds of the area.]{#p35451219}
- [[MFFlowDirection](mfflowdirection.htm "MFFlowDirection Object (Keigan Grid)"){#h384816
  .jumptemplate target="_self"}: uses as input a map of continuous data
  values such as a DEM and creates an output map of flow direction
  values.]{#p35451220}
- [[MFFlowDirectionSlide](mfflowdirectionslide.htm "MFFlowDirectionSlide Object (Keigan Grid)"){#h384958
  .jumptemplate target="_self"}: uses as input a map of continuous data
  values such as a digital elevation model (DEM) and creates an output
  map in which the cell values define a network of steepest
  paths.]{#p35451221}
- [[MFStream](mfstream.htm "MFStream Object (Keigan Grid)"){#h384959
  .jumptemplate target="_self"}: produces a map of a stream network in
  which each stream segment has a unique value.]{#p35451222}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
