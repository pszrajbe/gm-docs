### MFDatabase Object (GeoMedia Grid) {#t380694 .heading3}

The MFDatabase is a creatable object used to manage a collection of
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"} objects. The MFDatabase object can be
thought of as a GeoMedia Workspace.

## Properties {#p34803601 .heading2 fragmentid="900"}

- [[Count](count_gg_mfsupportlib_mfdatabaseobject_p.htm "Count Property (MFDatabase - GeoMedia Grid)Property (MFDatabase)"){#h383081
  .jumptemplate target="_self"}]{#p34803602}
- [[CurrentMFConnection](currentmfconnection.htm "CurrentMFConnection Property (MFDatabase - GeoMedia Grid)"){#h383082
  .jumptemplate target="_self"}]{#p34803603}
- [[CurrentStudyArea](currentstudyarea_gg_mfsupportlib_mfdatabaseobject_p.htm "CurrentStudyArea Property (MFDatabase - GeoMedia Grid)"){#h383083
  .jumptemplate target="_self"}]{#p34803604}
- [[GeoMediaApplicationObject](geomediaapplicationobject_gg_mfsupportlib_mfdatabaseobject_p.htm "GeoMediaApplicationObject Property (MFDatabase - GeoMedia Grid)"){#h383084
  .jumptemplate target="_self"}]{#p34803605}
- [[Item](item_gg_mfsupportlib_mfdatabaseobject_p.htm "Item Property (MFDatabase - GeoMedia Grid)"){#h383085
  .jumptemplate target="_self"}]{#p34803606}
- [[NewEnum](newenum.htm "NewEnum Property (MFDatabase - GeoMedia Grid)"){#h383086
  .jumptemplate target="_self"}]{#p34803607}
- [[Tools](tools.htm "Tools Property (MFDatabase - GeoMedia Grid)"){#h383087
  .jumptemplate target="_self"}]{#p34803608}

The properties of the MFDatabase object provide the following
information and controls:

- [Specify the number of connections in the collection.]{#p34803610}
- [Set and get the primary
  [MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982_2
  .jumptemplate target="_self"} object.]{#p34803611}
- [Set and get a pointer to the current
  [MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
  .jumptemplate target="_self"}.]{#p34803612}
- [Set and get the current GeoMedia application object.]{#p34803613}
- [Return the
  [MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982_3
  .jumptemplate target="_self"} object associated with a specified
  index.]{#p34803614}
- [NewEnum description]{#p34803615}
- [Tools description]{#p34803616}

## Methods {#p34803617 .heading2 fragmentid="58763"}

- [[AddMFConnection](addmfconnection.htm "AddMFConnection Method (MFDatabase - GeoMedia Grid)"){#h383058
  .jumptemplate target="_self"}]{#p34803618}
- [[Errors](errors_gg_mfsupportlib_mfdatabaseobject_m.htm "Errors Method (MFDatabase - GeoMedia Grid)"){#h383088
  .jumptemplate target="_self"}]{#p34803619}
- [[FindStudyArea](findstudyarea.htm "FindStudyArea Method (MFDatabase - GeoMedia Grid)"){#h383089
  .jumptemplate target="_self"}]{#p34803620}
- [[GetMFConnection](getmfconnection.htm "GetMFConnection Method (MFDatabase - GeoMedia Grid)"){#h383090
  .jumptemplate target="_self"}]{#p34803621}
- [[HasErrors](haserrors_gg_mfsupportlib_mfdatabaseobject_m.htm "HasErrors Method (MFDatabase - GeoMedia Grid)"){#h383091
  .jumptemplate target="_self"}]{#p34803622}
- [[ListGeoMediaConnections](listgeomediaconnections.htm "ListGeoMediaConnections Method (MFDatabase - GeoMedia Grid)"){#h383092
  .jumptemplate target="_self"}]{#p34803623}
- [[RemoveMFConnection](removemfconnection.htm "RemoveMFConnection Method (MFDatabase - GeoMedia Grid)"){#h383093
  .jumptemplate target="_self"}]{#p34803624}
- [[UpdateMFConnectionToGM](updatemfconnectionstogm.htm "UpdateMFConnectionsToGM Method (MFDatabase - GeoMedia Grid)"){#h383094
  .jumptemplate target="_self"}]{#p34803625}

The methods of the MFDatabase object provide the following information
and controls:

- [Add an
  [MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982_4
  .jumptemplate target="_self"} object to the collection.]{#p34803627}
- [Return a collection of errors produced by the most recent
  operation(s).]{#p34803628}
- [Return an
  [MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951_2
  .jumptemplate target="_self"} object, given the names of the Study
  Area and connection.]{#p34803629}
- [Given the connection name, return an
  [MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982_5
  .jumptemplate target="_self"} pointer.]{#p34803630}
- [Sets a flag to \"True\" when one or more errors occurred in the most
  recent operation, and \"False\" otherwise.]{#p34803631}
- [List the names of connections associated with the current GeoMedia
  workspace.]{#p34803632}
- [Remove an
  [MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982_6
  .jumptemplate target="_self"} object from the collection.]{#p34803633}
- [Update the collection of
  [MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982_7
  .jumptemplate target="_self"}s to include all currently available
  connections.]{#p34803634}

## Remarks {#p34803635 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
