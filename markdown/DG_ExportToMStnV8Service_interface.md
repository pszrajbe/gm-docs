# ExportToMstnV8Service Object

### Description

The **ExportToMstnV8Service** object makes use of the input seed file
contents for generating the output design (.*dgn*) file. The output
design (.*dgn*) file is in MicroStation v8 format.

The header information of the input template seed file is copied to the
output file. This includes information about the design file extent,
coordinate system information, unit information, and so forth. Also, all
of the active graphic elements from the input seed file are copied to
the output design file. All of the input data is exported to the output
file, to an existing model, specified by the user. The service exports
only the geometry (all of the geometry fields) from the input recordset.
Attributes are not exported.

### Remarks

Beginning with version 6.1.10, the "ExportToDGNPreserveFontSymbolOrigin"
registry entry under HKLM\\SOFTWARE\\Intergraph\\Applications can be
used to control the justification of point features with a font symbol.
This registry entry is a DWORD value and is optional. If the registry
entry is not found or is set to 0, the font symbol justification is set
to Center-Center. This allows the font symbol to be displayed the same
in both GeoMedia and MicroStation, but the origin is shifted when
displayed in MicroStation. If the registry entry is found and is set to
1 or non-zero, the service sets the justification of the point features
to Left-Bottom, such that the origin is the same in both GeoMedia and
MicroStation, but the symbol will be shifted when displayed in
MicroStation.
