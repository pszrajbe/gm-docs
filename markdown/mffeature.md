### MFFeature ObjecMFFeature Object (GeoMedia Grid) {#t380713 .heading3}

The MFFeature object represents a raster feature. It stores information
about the feature, including name, raster type (fixed or floating point
data values), map file path, and geographic projection and coordinate
system (map geometry).

## Properties {#p34811157 .heading2 fragmentid="900"}

- [[Connection](connection.htm "Connection Property (MFFeature - GeoMedia Grid)"){#h383112
  .jumptemplate target="_self"}]{#p34811158}
- [[Created](created_gg_mfsupportlib_mffeatureobject_p.htm "Created Property (MFFeature - GeoMedia Grid)"){#h383113
  .jumptemplate target="_self"}]{#p34811159}
- [[Feature](feature.htm "Feature Property (MFFeature - GeoMedia Grid)"){#h383114
  .jumptemplate target="_self"}]{#p34811160}
- [[GeoMediaApplicationObject](geomediaapplicationobject_gg_mfsupportlib_mffeatureobject_p.htm "GeoMediaApplicationObject Property (MFFeature - GeoMedia Grid)"){#h383115
  .jumptemplate target="_self"}]{#p34811161}
- [[Geometry](geometry.htm "Geometry Property (MFFeature - GeoMedia Grid)"){#h383116
  .jumptemplate target="_self"}]{#p34811162}
- [[ID](id_gg_mfsupportlib_mffeatureobject_p.htm "ID Property (MFFeature - GeoMedia Grid)"){#h383117
  .jumptemplate target="_self"}]{#p34811163}
- [[ImageDirty](imagedirty.htm "ImageDirty Property (MFFeature - GeoMedia Grid)"){#h383118
  .jumptemplate target="_self"}]{#p34811164}
- [[ImagePath](imagepath.htm "ImagePath Property (MFFeature - GeoMedia Grid)"){#h383119
  .jumptemplate target="_self"}]{#p34811165}
- [[IndexName](indexname.htm "IndexName Property (MFFeature - GeoMedia Grid)"){#h383120
  .jumptemplate target="_self"}]{#p34811166}
- [[Interpolation](interpolation.htm "Interpolation Property (MFFeature - GeoMedia Grid)"){#h382957
  .jumptemplate target="_self"}]{#p34811167}
- [[InterpolationOutputPrecision](interpolationoutputprecision_property.htm "InterpolationOutputPrecision Property (MFFeature - GeoMedia Grid)"){#h383121
  .jumptemplate target="_self"}]{#p34811168}
- [[InterpolationPreservationType](interpolationpreservationtype_property.htm "InterpolationPreservationType Property (MFFeature - GeoMedia Grid)"){#h383122
  .jumptemplate target="_self"}]{#p34811169}
- [[LastUsed](lastused.htm "LastUsed Property (MFFeature - GeoMedia Grid)"){#h383123
  .jumptemplate target="_self"}]{#p34811170}
- [[Map](map_gg_mfsupportlib_mffeatureobject_p.htm "Map Property (MFFeature - GeoMedia Grid)"){#h383124
  .jumptemplate target="_self"}]{#p34811171}
- [[MapPath](mappath.htm "MapPath Property (MFFeature - GeoMedia Grid)"){#h383125
  .jumptemplate target="_self"}]{#p34811172}
- [[Matrix](matrix.htm "Matrix Property (MFFeature - GeoMedia Grid)"){#h383126
  .jumptemplate target="_self"}]{#p34811173}
- [[Name](name_gg_mfsupportlib_mffeatureobject_p.htm "Name Property (MFFeature - GeoMedia Grid)"){#h383127
  .jumptemplate target="_self"}]{#p34811174}
- [[RasterDataType](rasterdatatype_gg_mffeatureobject_enumerations.htm "RasterDataType Property (MFFeature - GeoMedia Grid)"){#h383128
  .jumptemplate target="_self"}]{#p34811175}
- [[Records](records_gg_mfsupportlib_mffeatureobject_p.htm "Records Property (MFFeature - GeoMedia Grid)"){#h383129
  .jumptemplate target="_self"}]{#p34811176}
- [[SouceType](sourcetype_gg_mfsupportlib_mffeatureobject_p.htm "SourceType Property (MFFeature - GeoMedia Grid)"){#h383130
  .jumptemplate target="_self"}]{#p34811177}
- [[StudyArea](studyarea.htm "StudyArea Property (MFFeature - GeoMedia Grid)"){#h383131
  .jumptemplate target="_self"}]{#p34811178}
- [[StudyID](studyid.htm "StudyID Property (MFFeature - GeoMedia Grid)"){#h383132
  .jumptemplate target="_self"}]{#p34811179}
- [[SubType](subtype.htm "SubType Property (MFFeature - GeoMedia Grid)"){#h383133
  .jumptemplate target="_self"}]{#p34811180}

The properties of the MFFeature object provide the following information
and controls:

- [Set or get the connection name stored in the feature
  table.]{#p34811182}
- [Set or get the date the MFFeature was created.]{#p34811183}
- [Get a collection of errors (if any) that have occurred during the
  most recent operation.]{#p34811184}
- [Set of get the name of the vector feature from which the raster
  feature was generated.]{#p34811185}
- [Get a pointer to the GeoMedia Application Object.]{#p34811186}
- [Get or Set a pointer to the GeoMedia geometry associated with the
  current feature.]{#p34811187}
- [Get of set the unique ID for the current feature.]{#p34811188}
- [Get or set the interpolation method used when performing a \"CopyTo\"
  operation.]{#p34811189}
- [Define which preservation type is used during the Reprojection
  process.]{#p34811190}
- [Get or set the date that the feature was last used.]{#p34811191}
- [Get or set a pointer to a raster map.]{#p34811192}
- [Get or set the filepath to the internal raster map file.]{#p34811193}
- [Get or set the type of the raster map.]{#p34811194}
- [Get or set a pointer to a GeoMedia matrix object holding positional
  and translation information for the raster image.]{#p34811195}
- [Get or set a pointer to the name of the feature.]{#p34811196}
- [Get or set the raster data type.]{#p34811197}
- [Get or set a pointer to a GeoMedia recordset object.]{#p34811198}
- [Get or set the source type that describes the raster
  map.]{#p34811199}
- [Get or set a reference to the parent Study Area.]{#p34811200}
- [Get or set the ID of the Study Area to which the current feature
  belongs.]{#p34811201}
- [Provide a user-editable field for text describing the raster
  data.]{#p34811202}

## Methods {#p34811203 .heading2 fragmentid="58763"}

- [[CellResolutionIdentical](cellresolutionidentical.htm "CellResolutionIdentical Method (MFFeature - GeoMedia Grid)"){#h383134
  .jumptemplate target="_self"}]{#p34811204}
- [[CloseMap](closemap.htm "CloseMap Method (MFFeature - GeoMedia Grid)"){#h383135
  .jumptemplate target="_self"}]{#p34811205}
- [[CopyTo](copyto.htm "CopyTo Method (MFFeature - GeoMedia Grid)"){#h383136
  .jumptemplate target="_self"}]{#p34811206}
- [[Create](created_gg_mfsupportlib_mffeatureobject_p.htm "Created Property (MFFeature - GeoMedia Grid)"){#h383113_2
  .jumptemplate target="_self"}]{#p34811207}
- [[CreateMap](createmap.htm "CreateMap Method (MFFeature - GeoMedia Grid)"){#h383137
  .jumptemplate target="_self"}]{#p34811208}
- [[Delete](delete_gg_mfsupportlib_mffeatureobject_m.htm "Delete Method (MFFeature - GeoMedia Grid)"){#h383138
  .jumptemplate target="_self"}]{#p34811209}
- [[EndCopyTo](endcopyto.htm "EndCopyTo Method (MFFeature - GeoMedia Grid)"){#h383139
  .jumptemplate target="_self"}]{#p34811210}
- [[Export](export.htm "Export Method (MFFeature - GeoMedia Grid)"){#h383140
  .jumptemplate target="_self"}]{#p34811211}
- [[HasErrors](haserrors_gg_mfsupportlib_mffeatureobject_m.htm "HasErrors Method (MFFeature - GeoMedia Grid)"){#h383141
  .jumptemplate target="_self"}]{#p34811212}
- [[Import](import_gg_mfsupportlib_mffeatureobject_m.htm "Import Method (MFFeature - GeoMedia Grid)"){#h383142
  .jumptemplate target="_self"}]{#p34811213}
- [[LoadRef](loadref_gg_mfsupportlib_mffeatureobject_m.htm "LoadRef Method (MFFeature - GeoMedia Grid)"){#h383143
  .jumptemplate target="_self"}]{#p34811214}
- [[MapPathExists](mappathexists.htm "MapPathExists Method (MFFeature - GeoMedia Grid)"){#h383144
  .jumptemplate target="_self"}]{#p34811215}
- [[NameMap](namemap.htm "NameMap Method (MFFeature - GeoMedia Grid)"){#h383145
  .jumptemplate target="_self"}]{#p34811216}
- [[OpenMap](openmap.htm "OpenMap Method (MFFeature - GeoMedia Grid)"){#h383146
  .jumptemplate target="_self"}]{#p34811217}
- [[SaveMap](savemap.htm "SaveMap Method (MFFeature - GeoMedia Grid)"){#h383147
  .jumptemplate target="_self"}]{#p34811218}
- [[SetAttribute](setattribute.htm "SetAttribute Method (MFFeature - GeoMedia Grid)"){#h383148
  .jumptemplate target="_self"}]{#p34811219}
- [[ShiftMapOrigin](shiftmaporigin.htm "ShiftMapOrigin Method (MFFeature - GeoMedia Grid)"){#h383149
  .jumptemplate target="_self"}]{#p34811220}
- [[Update](update_gg_mfsupportlib_mffeatureobject_m.htm "Update Method (MFFeature - GeoMedia Grid)"){#h383150
  .jumptemplate target="_self"}]{#p34811221}

The methods of the MFFeature object provide the following controls and
information:

- [Close the internal raster map and delete the map
  pointer.]{#p34811223}
- [Copy the current feature a a target Study Area, reprojecting the data
  as necessary.]{#p34811224}
- [Create a raster map, of size defined by the extents of the parent
  Study Area.]{#p34811225}
- [Delete a specified feature.]{#p34811226}
- [Cancel the CopyTo operation.]{#p34811227}
- [Insert a raster map into a GeoMedia map view.]{#p34811228}
- [Create a raster map using the data and geographic information of a
  GeoMedia feature.]{#p34811229}
- [Reload information about the current feature from the
  warehouse.]{#p34811230}
- [Using the feature name as a base, assign a unique name to the raster
  map derived from the feature.]{#p34811231}
- [Open a raster map and store the map pointer internally.]{#p34811232}
- [Save the internal raster map.]{#p34811233}
- [Get or set the attribute name associating the raster map with a
  GeoMedia feature table field.]{#p34811234}
- [Shift the origin of the raster map to reflect its relation to the
  parent Study Area\'s extents.]{#p34811235}
- [Update the current record in the database.]{#p34811236}

## Remarks {#p34811237 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
