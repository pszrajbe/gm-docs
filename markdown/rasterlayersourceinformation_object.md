### RasterLayerSourceInformation Object (GeoMedia Grid) {#t380641 .heading3}

The RasterLayerSourceInformation object identifies a specific feature in
a specific study area in a specific connection.  This information is
then passed to the
[TransformWorldCoordinate](transformworldcoordinate_method.htm "TransformWorldCoordinate Method (RasterQuery - GeoMedia Grid)"){#h382987
.jumptemplate target="_self"} function to return a
[RasterLayerCellInformation](rasterlayercellinformation_object.htm "RasterLayerCellInformation Object (GeoMedia Grid)"){#h382942
.jumptemplate target="_self"} object.  In addition to manually
populating the properties, this object can also be populated by calling
the
[ReadGridInformationFromLegendEntry](readgridinformationfromlegendentry_method.htm "ReadGridInformationFromLegendEntry Method (RasterQuery - GeoMedia Grid)"){#h382988
.jumptemplate target="_self"} method in the
[RasterQuery](rasterquery_object.htm "RasterQuery Object (GeoMedia Grid)"){#h382941
.jumptemplate target="_self"} object.

## Properties {#p34451987 .heading2 fragmentid="900"}

- [[ConnectionId](connectionid_property.htm "ConnectionId Property (RasterLayerSourceInformation - GeoMedia Grid)"){#h382999
  .jumptemplate target="_self"}]{#p34451988}
- [[StudyAreaId](studyareaid_property.htm "StudyAreaId Property (RasterLayerSourceInformation - GeoMedia Grid)"){#h383000
  .jumptemplate target="_self"}]{#p34451989}
- [[FeatureId](featureid_property.htm "FeatureId Property (RasterLayerSourceInformation - GeoMedia Grid)"){#h383001
  .jumptemplate target="_self"}]{#p34451990}

The properties of the RasterLayerSourceInformation object provide the
following information and controls:

- [A pointer to a an MFConnection object inside the MFDatabase
  object.]{#p34451992}
- [A pointer to an MFStudyArea object inside the MFConnection
  object.]{#p34451993}
- [A pointer to an MFFeature object inside the MFStudyArea
  object.]{#p34451994}

## Methods {#p34451995 .heading2 fragmentid="58763"}

There are no methods associated with the RasterLayerSourceInformation
object.

## Remarks {#p34451997 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
