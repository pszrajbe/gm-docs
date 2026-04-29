# ExportToDesignFileService Object

### Description

The **ExportToDesignFileService** object provides an automation model
for an application developer to export geometry data from any GDO
compliant read/write or read-only warehouse connection to the
Microstation design file (.dgn) format. The service supports exporting
geometry to a 2D or 3D design file.

### Remarks

Microstation design files have a size limitation of 32 MB. The
**ExportToDesignFileService** object keeps track of this limitation when
writing graphic elements to the output design file.

The **ExportToDesignFileService** object doesn't export feature class
attribute data since target file format doesn't handle attribute data.
However, an element can optionally contain auxiliary data, referred to
as attribute data or attribute linkage data. This data can consist of a
link to an associated database or any other information that pertains to
the element.

Beginning with version 5.2, point features can be exported as
MicroStation shared cells.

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
