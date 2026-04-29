### MFStudyArea Object (GeoMedia Grid) {#t380760 .heading3}

The MFStudyArea object stores information about a GeoMedia Grid Study
Area, and also manages the creation, addition, and removal of
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956
.jumptemplate target="_self"} objects..

Study Areas are used to manage grid layers and facilitate grid analysis.
A Study Area specifies the location and extent, geographic projection
and coordinate system, and cell resolution of the grid layers belonging
to it.

## Properties {#p34836532 .heading2 fragmentid="900"}

- [[Active](active_gg_mfsupportlib_mfstudyareaobject_p.htm "Active Property(MFStudyArea - GeoMedia Grid)"){#h383202
  .jumptemplate target="_self"}]{#p34836533}
- [[CellRes](cellres_gg_mfsupportlib_mfstudyareaobject_p.htm "CellRes Property (MFStudyArea - GeoMedia Grid)"){#h383203
  .jumptemplate target="_self"}]{#p34836534}
- [[ComputationBaseUnits](computationbaseunits_property.htm "ComputationBaseUnits Property (MFStudyArea - GeoMedia Grid)"){#h383204
  .jumptemplate target="_self"}]{#p34836535}
- [[ConnectionName](connectionname_gg_mfsupportlib_mfstudyareaobject_p.htm "ConnectionName Property (MFStudyArea - GeoMedia Grid)"){#h383205
  .jumptemplate target="_self"}]{#p34836536}
- [[CoordGUID](coordguid.htm "CoordGUID Property (MFStudyArea - GeoMedia Grid)"){#h383206
  .jumptemplate target="_self"}]{#p34836537}
- [[CoordSystem](coordsystem_gg_mfsupportlib_mfstudyareaobject_p.htm "CoordSystem Property (MFStudyArea - GeoMedia Grid)"){#h382981
  .jumptemplate target="_self"}]{#p34836538}
- [[Count](count_gg_mfsupportlib_mfstudyareaobject_p.htm "Count Property (MFStudyArea - GeoMedia Grid)"){#h383207
  .jumptemplate target="_self"}]{#p34836539}
- [[Created](created_gg_mfsupportlib_mfstudyareaobject_p.htm "Created Property (MFStudyArea - GeoMedia Grid)"){#h383208
  .jumptemplate target="_self"}]{#p34836540}
- [[Extent](extent_gg_mfsupportlib_mfstudyareaobject_p.htm "Extent Property (MFStudyArea - GeoMedia Grid)"){#h383209
  .jumptemplate target="_self"}]{#p34836541}
- [[ID](id_gg_mfsupportlib_mfstudyareaobject_p.htm "ID Property (MFStudyArea - GeoMedia Grid)"){#h383210
  .jumptemplate target="_self"}]{#p34836542}
- [[Name](name_gg_mfsupportlib_mfstudyareaobject_p.htm "Name Property (MFStudyArea - GeoMedia Grid)"){#h383211
  .jumptemplate target="_self"}]{#p34836543}
- [[Records](records_gg_mfsupportlib_mfstudyareaobject_p.htm "Records Property (MFStudyArea - GeoMedia Grid)"){#h383212
  .jumptemplate target="_self"}]{#p34836544}
- [[TableName](tablename.htm "TableName Property (MFStudyArea - GeoMedia Grid)"){#h383213
  .jumptemplate target="_self"}]{#p34836545}

The properties of the MFStudyArea object provide the following
information and controls

- [Indicate whether the Study Area is active.]{#p34836547}
- [Specify raster cell resolution.]{#p34836548}
- [ComputationalBaseUnits definition]{#p34836549}
- [Retrieve the name of the connection with which the Study Area is
  associated.]{#p34836550}
- [Get or set the CoordGUID representing a GeoMedia CoordGUID,
  identifying the projection and coordinate information for the Study
  Area.]{#p34836551}
- [Set or get the pointer to a GeMedia CoordSystem object.]{#p34836552}
- [Specify the number of
  [MFFeatures](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956_2
  .jumptemplate target="_self"} in the collection.]{#p34836553}
- [Returns or sets the Study Area creation date.]{#p34836554}
- [Get a collection of errors that occurred during an
  operation.]{#p34836555}
- [Given the extent direction, sets or gets the extent
  value.]{#p34836556}
- [Set or get the unique ID for the Study Area.]{#p34836557}
- [Specify the name of the Study Area.]{#p34836558}
- [Set or get a pointer to a GeoMedia recordset object.]{#p34836559}
- [Set or get the table name for the Study Area.]{#p34836560}

## Methods {#p34836561 .heading2 fragmentid="58763"}

- [[AddMFFeature](addmffeature.htm "AddMFFeature Method (MFStudyArea - GeoMedia Grid)"){#h383155
  .jumptemplate target="_self"}]{#p34836562}
- [[AppendMFFeature](appendmffeature.htm "AppendMFFeature Method (MFStudyArea - GeoMedia Grid)"){#h383214
  .jumptemplate target="_self"}]{#p34836563}
- [[BuildGeometryFromStudyArea](buildgridgeometryfromstudyarea.htm "BuildGridGeometryFromStudyArea Method (MFStudyArea - GeoMedia Grid)"){#h383215
  .jumptemplate target="_self"}]{#p34836564}
- [[BuildGeometryFromStudyAreaWithoutScale](buildgridgeometryfromstudyareawithoutscale.htm "BuildGridGeometryFromStudyAreaWithoutScale Method (MFStudyArea - GeoMedia Grid)"){#h383216
  .jumptemplate target="_self"}]{#p34836565}
- [[Create](create_gg_mfsupportlib_mfstudyareaobject_m.htm "Create Method (MFStudyArea - GeoMedia Grid)"){#h383217
  .jumptemplate target="_self"}]{#p34836566}
- [[CreateDB](createdb.htm "CreateDB Method (MFStudyArea - GeoMedia Grid)"){#h383218
  .jumptemplate target="_self"}]{#p34836567}
- [[Delete](delete_gg_mfsupportlib_mfstudyareaobject_m.htm "Delete Method (MFStudyArea - GeoMedia Grid)"){#h383219
  .jumptemplate target="_self"}]{#p34836568}
- [[Errors](errors_gg_mfsupportlib_mfstudyareaobject_m.htm "Errors Method (MFStudyArea - GeoMedia Grid)"){#h383220
  .jumptemplate target="_self"}]{#p34836569}
- [[GetByRef](getbyref.htm "GetByRef Method (MFStudyArea - GeoMedia Grid)Method (MFStudyArea)"){#h383221
  .jumptemplate target="_self"}]{#p34836570}
- [[GetFilteredFeatureList](getfilteredfeaturelist.htm "GetFilteredFeatureList Method (MFStudyArea - GeoMedia Grid)"){#h383222
  .jumptemplate target="_self"}]{#p34836571}
- [[GetMFFeature](getmffeature.htm "GetMFFeature Method (MFStudyArea - GeoMedia Grid)"){#h383223
  .jumptemplate target="_self"}]{#p34836572}
- [[GetUniqueFeatureName](getuniquefeaturename.htm "GetUniqueFeatureName Method (MFStudyArea - GeoMedia Grid)"){#h383224
  .jumptemplate target="_self"}]{#p34836573}
- [[HasErrors](haserrors_gg_mfsupportlib_mfstudyareaobject_m.htm "HasErrors Method (MFStudyArea - GeoMedia Grid)"){#h383225
  .jumptemplate target="_self"}]{#p34836574}
- [[IsFeatureNameUnique](isfeaturenameunique.htm "IsFeatureNameUnique Method (MFStudyArea - GeoMedia Grid)"){#h383226
  .jumptemplate target="_self"}]{#p34836575}
- [[Item](item_gg_mfsupportlib_mfstudyareaobject_m.htm "Item Method (MFStudyArea - GeoMedia Grid)"){#h383227
  .jumptemplate target="_self"}]{#p34836576}
- [[LoadCoordSystem](loadcoordsystem.htm "LoadCoordSystem Method (MFStudyArea - GeoMedia Grid)"){#h383228
  .jumptemplate target="_self"}]{#p34836577}
- [[LoadRef](loadref_gg_mfsupportlib_mfstudyareaobject_m.htm "LoadRef Method (MFStudyArea - GeoMedia Grid)"){#h383229
  .jumptemplate target="_self"}]{#p34836578}
- [[OpenMFDB](openmfdb_gg_mfsupportlib_mfstudyareaobject_m.htm "OpenMFDB Method (MFStudyArea - GeoMedia Grid)"){#h383230
  .jumptemplate target="_self"}]{#p34836579}
- [[Overlap](overlap.htm "Overlap Method (MFStudyArea - GeoMedia Grid)"){#h383231
  .jumptemplate target="_self"}]{#p34836580}
- [[ParentConnection](parentconnection.htm "ParentConnection Method (MFStudyArea - GeoMedia Grid)"){#h383232
  .jumptemplate target="_self"}]{#p34836581}
- [[RemoveByRef](removebyref.htm "RemoveByRef Method (MFStudyArea - GeoMedia Grid)"){#h383160
  .jumptemplate target="_self"}]{#p34836582}
- [[RemoveMFFeature](removemffeature.htm "RemoveMFFeature Method (MFStudyArea - GeoMedia Grid)"){#h383159
  .jumptemplate target="_self"}]{#p34836583}
- [[TSCoordSysMatches](tscoordsysmatches.htm "TSCoordSysMatches Method (MFStudyArea - GeoMedia Grid)"){#h383233
  .jumptemplate target="_self"}]{#p34836584}
- [[Update](update_gg_mfsupportlib_mfstudyareaobject_m.htm "Update Method (MFStudyArea - GeoMedia Grid)"){#h383234
  .jumptemplate target="_self"}]{#p34836585}
- [[VerifyStudyPath](verifystudypath.htm "VerifyStudyPath Method (MFStudyArea - GeoMedia Grid)"){#h383168
  .jumptemplate target="_self"}]{#p34836586}

The methods of the MFStudyArea object provide the following controls and
information:

- [Create a new
  [MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956_3
  .jumptemplate target="_self"}.]{#p34836588}
- [BuildGeometryFromStudyArea]{#p34836589}
- [BuildGeometryFromStudyAreaWithoutScale]{#p34836590}
- [Create]{#p34836591}
- [CreateDB]{#p34836592}
- [Append an
  [MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956_4
  .jumptemplate target="_self"} to the collection of
  MFFeatures.]{#p34836593}
- [Delete the Study Area.]{#p34836594}
- [Get an MFFeature that matches a unique ID.]{#p34836595}
- [Populate a feature array with MFFeature objects that match a
  filter.]{#p34836596}
- [Get an
  [MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956_5
  .jumptemplate target="_self"} by index.]{#p34836597}
- [Create a unique feature name, based on a user-proposed
  name.]{#p34836598}
- [Set a flag if errors have occurred during the most recent
  operation.]{#p34836599}
- [Determine whether a feature name is already in use in the Study
  Area.]{#p34836600}
- [Load and initialize the internal CoordSystem object.]{#p34836601}
- [Load current Study Area information from the database.]{#p34836602}
- [Open the feature table and load all the features into the
  [MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956_6
  .jumptemplate target="_self"} collection.]{#p34836603}
- [Determine whether two Study Areas overlap spatially.]{#p34836604}
- [Return the
  [MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
  .jumptemplate target="_self"} pointer for the current Study
  Area.]{#p34836605}
- [Shift the origin of all features within the Study Area.]{#p34836606}
- [Remove from the collection the feature having a given
  ID.]{#p34836607}
- [Remove from the collection a feature based on index.]{#p34836608}
- [Update the record in the Study Area database.]{#p34836609}
- [Update]{#p34836610}
- [VerifyStudyPath]{#p34836611}

## Remarks {#p34836612 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
