# ExportToGeoRSSService Object

### Description

The **The ExportToGeoRSSService** object provides GeoMedia-based
applications with the ability to export input recordsets into RSS with
GeoRSS GML elements. You can export geometry and attribute data from one
or more input GRecordsets into RSS with GeoRSS GML 3.1.1 format. The
**ExportToGeoRSSService** object lets you write RSS with GeoRSS GML to a
file or any other custom object that supports persistence.

You can choose to export a single **GRecordset** or a **GMRecordsets**
collection.

You can specify the text for the title, link or description of channel
element. If you do not specify any of these, empty values are specified
accordingly.

Item elements correspond to records in the input recordset, so the sub
elements of each item come from the record's attribute values. All
non-graphic **GFields** of the input recordset are exported by the
service. Only the primary geometry field is used; any secondary geometry
fields and binary fields are ignored. If the geometry field value is
null, the record is not output as an Item. No geometry validation is
performed; if there are invalid geometries from the input recordset,
they are written \"as is.\"

The field name is used as the tag. It is expected that the input
recordset contains the relevant RSS fields (Title, Link, and
Description) so that the output is valid according to the RSS
specification.

When multiple GRecordset objects are being exported to GeoRSS, records
of all **GRecordsets** are exported as items in the same channel. The
following diagram shows how **GRecordsets** are mapped to the GeoRSS
elements.

![](rss.gif){vspace="0" hspace="0" border="0"}

In the diagram, there are two feature classes, States and Rivers. Each
record of the States feature class corresponds to a single item, and the
geometry corresponds to the \<georss:where\> element in GML format.
Similarly, each record of the Rivers feature class corresponds to a
single item, and the geometry corresponds to the \<georss:where\>
element in GML format.
