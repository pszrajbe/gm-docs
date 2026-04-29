### MFConnection Object (Grid Analysis) {#t380671 .heading3}

The MFConnection object manages the creation, addition, and removal of
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} objects.

## Properties {#p34779737 .heading2 fragmentid="900"}

- [[ConnectionName](connectionname_gg_mfsupportlib_mfconnectionobject_p.htm "ConnectionName Property (MFConnection - Grid Analysis)"){#h383037
  .jumptemplate target="_self"}]{#p34779738}
- [[Count](count_gg_mfsupportlib_mfconnectionobject_p.htm "Count Property (MFConnection - Grid Analysis)"){#h383038
  .jumptemplate target="_self"}]{#p34779739}
- [[CurrentStudyArea](currentstudyarea_gg_mfsupportlib_mfconnectionobject_p.htm "CurrentStudyArea Property (MFConnection - Grid Analysis)"){#h383039
  .jumptemplate target="_self"}]{#p34779740}
- [[GeoMediaApplicationObject](geomediaapplicationobject_gg_mfsupportlib_mfconnectionobject_p.htm "GeoMediaApplicationObject Property (MFConnection - Grid Analysis)"){#h383040
  .jumptemplate target="_self"}]{#p34779741}
- [[IsOpen](isopen.htm "IsOpen Property (MFConnection - Grid Analysis)"){#h383041
  .jumptemplate target="_self"}]{#p34779742}
- [[Item](item_gg_mfsupportlib_mfconnectionobject_p.htm "Item Property (MFConnection - Grid Analysis)"){#h383042
  .jumptemplate target="_self"}]{#p34779743}
- [[ItemByRef](itembyref.htm "ItemByRef Property (MFConnection - Grid Analysis)"){#h383043
  .jumptemplate target="_self"}]{#p34779744}

The properties of the MFConnection object provide the following
information and controls:

- [The GeoMedia connection name for the MFConnection object]{#p34779746}
- [The number of Study Areas in the connection.]{#p34779747}
- [Get or set the current
  [MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951_2
  .jumptemplate target="_self"} pointer.]{#p34779748}
- [Set and get the current GeoMedia application pointer.]{#p34779749}
- [Determine whether the GeoMedia connection for the MFConnection object
  is open.]{#p34779750}
- [Return the
  [MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951_3
  .jumptemplate target="_self"} object corresponding to an
  index.]{#p34779751}
- [Return the
  [MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951_4
  .jumptemplate target="_self"} object corresponding to an
  ID.]{#p34779752}

## Methods {#p34779753 .heading2 fragmentid="58763"}

- [[AddMFStudyArea](addmfstudyarea.htm "AddMFStudyArea Method (MFConnection - Grid Analysis)"){#h383044
  .jumptemplate target="_self"}]{#p34779754}
- [[Create](create_gg_mfsupportlib_mfconnectionobject_m.htm "Create Method (MFConnection - Grid Analysis)"){#h383045
  .jumptemplate target="_self"}]{#p34779755}
- [[Errors](errors_gg_mfsupportlib_mfconnectionobject_m.htm "Errors Method (MFConnection - Grid Analysis)"){#h383046
  .jumptemplate target="_self"}]{#p34779756}
- [[GetMFStudyArea](getmfstudyarea.htm "GetMFStudyArea Method (MFConnection - Grid Analysis)"){#h383047
  .jumptemplate target="_self"}]{#p34779757}
- [[GetUniqueStudyName](getuniquestudyname.htm "GetUniqueStudyName Method (MFConnection - Grid Analysis)"){#h383048
  .jumptemplate target="_self"}]{#p34779758}
- [[HasErrors](haserrors_gg_mfsupportlib_mfconnectionobject_m.htm "HasErrors Method (MFConnection - Grid Analysis)"){#h383049
  .jumptemplate target="_self"}]{#p34779759}
- [[MakeGridFolderPath](makegridfolderpath.htm "MakeGridFolderPath Method (MFConnection - Grid Analysis)"){#h383050
  .jumptemplate target="_self"}]{#p34779760}
- [[OpenMFDB](openmfdb_gg_mfsupportlib_mfconnectionobject_m.htm "OpenMFDB Method (MFConnection - Grid Analysis)"){#h383051
  .jumptemplate target="_self"}]{#p34779761}
- [[RemoveMFStudyArea](removemfstudyarea.htm "RemoveMFStudyArea Method (MFConnection - Grid Analysis)"){#h383052
  .jumptemplate target="_self"}]{#p34779762}
- [[RemoveStudyAreaByRef](removestudyareabyref.htm "RemoveStudyAreaByRef Method (MFConnection - Grid Analysis)"){#h383053
  .jumptemplate target="_self"}]{#p34779763}
- [ReOpen]{#p34779764}
- [[StudyAreaNameExists](studyareanameexists.htm "StudyAreaNameExists Method (MFConnection - Grid Analysis)"){#h383055
  .jumptemplate target="_self"}]{#p34779765}

The methods of the MFConnection object provide the following information
and controls:

- [Add a Study Area to the collection]{#p34779767}
- [Initialize a new MFConnection object.]{#p34779768}
- [Return the collection of ErroMessage objects.]{#p34779769}
- [Return a named Study Area.]{#p34779770}
- [Return a unique Study Area name based on a template.]{#p34779771}
- [Check for errors in the most recent operation.]{#p34779772}
- [Create the grid Study Area path in the Warehouse
  directory.]{#p34779773}
- [Remove a Study Area from the collection, either by name or
  ID.]{#p34779774}
- [Reopen a closed connection.]{#p34779775}
- [Determine whether a Study Area name is in use in the
  collection.]{#p34779776}

## Remarks {#p34779777 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
