# ExportToMapInfoService Object

### Description

The **ExportToMapInfoService** object allows the user to export feature
class geometry and attribute data from any read-write warehouse
connection to a set of ASCII files (MIF and MID) that can be imported
into MapInfo tables using the Import command from a MapInfo application.

**InputRecordset** and **OutputFileName** are required properties. They
need to be set before the **Execute** method is called.
**InputGeometryFieldName** and **OutputCoordSystemDescription** are
optional properties. If the **InputGeometryFieldName** property is not
set, the primary geometry field is determined through extensions on the
input recordset. If the primary geometry field is not found, the first
geometry field encountered in the input recordset is exported. No
coordinate system transformation of the input geometry is performed by
this service. The geometry, as it appears in the input recordset, is
assumed to be in the correct coordinate system. Any transformation of
the data must be performed by the client prior to the utilization of
this service. The **OutputCoordSystemDescription** property is a text
string that specifies the particular MapInfo coordinate system that is
applicable to the geometry data in the output MIF file. If the
**OutputCoordSystemDescription** property is not set, no coordinate
system information is written to the output MIF file; however, if the
property is set, the specified string value is written to the MIF file
header.

### Remarks

The **ExportToMapInfoService** object has the following limitations:

- Coverage geometry is not exported.
- Long binary attribute data is not exported. Memo attribute data is
  exported as a char with a maximum length of 254.

**Note** on versions: The **ExportToMapInfoService** object currently
generates MIF and MID files that are compatible with MapInfo
Professional 4.5. To enable the MapInfo product to import polygon and
polyline objects that have more than 32K nodes, \"Version 450\" is
written in the first line of the MIF file header.
