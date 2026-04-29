# Extensions & Extended Properties

GetExtension, which is implemented on the GDatabase, GTableDef, GIndex,
GRecordset, and GField objects, is the method by which a data server or
pipe provides access to objects that add functionality outside the scope
of GDO. The GDO specification levies no requirements on the returned
extension object except that it must be an OLE Automation interface.\
\
Some extensions are common, being supported by multiple data servers or
pipes. Others are unique to an individual data server or pipe. The
extensions available in any given context are only made known via
documentation.\
\
The only GDO extension that is commonly implemented is the
ExtendedPropertySet. This extension provides a simple set of extended
properties for the given object. As with extensions, some extended
properties are supported by multiple data servers or pipes, while others
are unique to an individual data server or pipe. Extended properties,
too, are made known only via documentation.\
\

## The GetExtension Method

The GDO specification includes a mechanism on the GDatabase, GTableDef,
GIndex, GRecordset, and GField objects to expose additional capabilities
associated with a data server or pipe. These extensions typically
provide additional capabilities associated with object.\
\
The syntax for retrieving the extension object is:\
dim objExt as Object\
set objExt = myObject.GetExtension(\"ExtensionName\")\
\
where myObject is a reference to one of the GDO objects. ExtensionName
is replaced by one of the names specified in the Extensions tables in
the last section. You may strongly type the extension object.\
\

## The Extended PropertySet.GetValue and .SetValue Methods

This extension may appear on the GDatabase, GTableDef, Gindex,
GRecordset, or GField objects. Common usage is restricted to GDatabase,
GRecordset, and GField. To obtain a reference to the extension, exercise
the GetExtension method of the object using the name
\"ExtendedPropertySet.\"

### ExtendedPropertySet Interface

The ExtendedPropertySet exposes a set of properties that apply to the
parent object. Each property can be thought of as a Name/Value pair. The
interface of the extension exposes two methods,
[GetValue](GD_GetValue_Method.htm) and
[SetValue](GD_SetValue_Method.htm).\
\
For example, the GRecordset output by the OriginatingPipe object
supports the ExtendedPropertySet extension as a means of providing
access to the client side metadata information about the recordset's
underlying table and fields. The method, GetValue, returns the value of
the property specified by the input argument. The input argument
corresponds to the names of the fields in the metadata tables. The
available values are specified below.\
\
The syntax for retrieving the value is:\
\
dim strValue as Variant\
strValue = objExtendedPropertySet.GetValue(\"Property\")\
\
where objExtendedPropertySet is a reference to an ExtendedPropertySet
object retrieved through GetExtension from either the GRecordset or the
GField objects. Property is replaced by one of the names specified in
the Extended Properties tables in the following section.\
\

## GMProperties and GMProperty

This collection and object offer an extended version of the
ExtendedPropertySet interface, including the ability to iterate through
the available properties, remove properties, and rename properties. The
PropertySet property found on the Document, Query, Legend, LegendEntry,
Library, and Map Window, Data Window, and Layout Window objects is typed
as GMProperties rather than as ExtendedPropertySet. While it is
API-compatible in that its interface is a superset of
ExtendedPropertySet, the methods SetValue and GetValue are marked as
hidden and are phased out for these objects. Software should be
converted to direct use of the GMProperties and GMProperty interfaces.

### Differences between ExtendedPropertySet and GMProperties/GMProperty

ExtendedPropertySet is an interface definition. There are (at least) two
implementations of it.

First, there is the **ExtendedPropertySet** object. It is available as
an extension \[xx.GetExtension ("ExtendedPropertySet")\] on recordsets
and fields exposed by **OriginatingPipe**. It is read-only, has a fixed
and documented set of extended properties, and it is exclusively used
for exposing metadata pulled via MetadataService, and so forth.

Second, there is the **GenericExtendedPropertySet** object. As its name
implies, it is a more open-ended version of the **ExtendedPropertySet**
object. This is what is exposed as the **PropertySet** property on the
**Document** object, **Query** object, **LegendEntry** object, and so
forth. It persists in the GeoWorkspace, is read-write, and as a
consequence of being read-write it has a completely open-ended set of
contents. It can be used by an application, and it can fire events when
it is changed.

A basic problem with both of these, but worse for the second because of
the unknown nature of its contents, is that because they use a
*property-set* metaphor rather than a *collection metaphor*, their
contents are not discoverable. So if you know what you put in there, you
can get it out, but you can't find out what anybody else put in there.

As a result, to improve the utility of the
**GenericExtendedPropertySet** object, the **GMProperties** interface
was added. It is an alternate interface implemented by the
**GenericExtendedPropertySet** object, and it exposes and manipulates
exactly the same data as the **ExtendedPropertySet** interface. If you
add an extended property through the **ExtendedPropertySet** object, you
can get it through **GMProperties**. The key differences are:

It has a **Count** property which describes how many items are in the
property set.

It can be iterated through (that is, its contents can be discovered).

Its **GMProperty** members can be renamed.

Its **GMProperty** members can be removed.

The following code snippet demonstrates how the two objects are used.

` Dim objDocument As Document`\
`Dim objGEPS As ExtendedPropertySet`\
`Dim objProperties As GMProperties`\
`Dim objProperty As New GMProperty`\
`Dim vValue As Variant`\
\
`Set objProperties = objDocument.PropertySet`\
`objProperty.Name = "SomePropertyName"`\
`objProperty.Value = "some value"`\
`objProperties.Append objProperty`\
\
`' either`\
`Set objGEPS = objDocument.PropertySet`\
`' or`\
`Set objGEPS = objProperties`\
\
`vValue = bjGEPS.GetValue("SomePropertyName")`\
`MsgBox vValue ' will be the string "some value"`\
`vValue = "a new value"`\
`objGEPS.SetValue "AnotherPropertyName", vValue`\
\
`MsgBox objProperties("AnotherPropertyName").Value ' will be the string "a new value"`\

## Extensions and Extended Properties of GDatabase, GRecordset, and GField Objects

This section lists the following categories of extensions/extended
properties:\
\

- Common (general server) extensions or extended properties; can apply
  to GDatabase or GField.
- Server-specific extensions or extended properties; can apply to
  GDatabase or GField.
- Client (OriginatingPipe) extensions or extended properties; can apply
  to GRecordset or GField.

### GDatabase Server-specific Extensions

The following extensions may be retrieved:\

  --------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Extension Name**    **Object Type Returned**
  NativeSpatialQuery    NativeSpatialQuery. Purpose: Provides an Oracle spatial query pass-through capability. ***This extension is only applicable to the Oracle Object Model server.***
  ExecuteSQL            [ExecuteSQL](GD_ExecuteSQL_Interface.htm). Purpose: Provide capability to execute non-select SQL statements and call stored procedures with input/output arguments. ***This extension is only applicable to the Oracle Object Model server.***
  CapabilitiesElement   GetCapabilities. ***This extension is only applicable to the WFS, WMS and WMTS servers.***
  --------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### GDatabase Common Extended Properties

The following extended properties may be retrieved:

  ---------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**            **Returned Value**
  DisableModificationLogging   This read-write, Boolean property allows you to alter the behavior of the data server. Set the property value to True to disable modification-logging operations in the data server. Set it to False to restore modification-logging operations to the previous state (i.e., if modification logging was disabled in the call to GDatabase.OpenDatabase, setting this property to False will not enable modification logging). It is used, typically, to disable modification logging when a newly created table is being populated. If the table is new there can be no client queries that refer to it so the modification log will not be useful. This property is relevant only to read/write data servers.
  ConnectPropertyIsDynamic     This read-only, Boolean property is related to the Connect property of the GDatabase object. After a connection is successfully opened, the Connect property typically reflects the value of the Source argument to GDatabase.OpenDatabase. Under some circumstances (e.g., see StorePassword registry entry), the value of the Connect property may change during the course of a session. If it can change, the data server must expose this property with a value of True.
  SessionID                    This read-only, long property exposes the SessionID for the connection to the server. The value will appear in the GModifications table entries that are generated during the session. This property is relevant only to read/write data servers.
  gdbIndexIntersect            This read-only, Boolean property indicates whether the data server supports the optional coarse overlap spatial filter operator (see GDatabase.OpenRecordset). In practice, the client determines whether the operator is supported based only on the presence of this property, not on its value. The value will be ignored.
  DefaultCoordinateSystem      This read/write, text-valued property exposes the CSGUID of the user-designated default coordinate system for the warehouse. A coordinate system with the designated CSGUID must appear in the coordinate system table, and the format must be identical with the possible exception of case (i.e.: validation is not case-sensitive). Servers that expose this property are obligated only to manage the validation, storage and retrieval of the value. If no default coordinate system has been defined, or if the specified CSGUID does not appear in the GCoordinateSystemTable, the value of this property will be NULL.
  GetCapabilitiesResponse      This read-only, String property returns the value of the GetCapabilities response, and is interoperable with .NET
  ---------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### GRecordset OriginatingPipe-supported Extensions

The following extensions may be retrieved:

  ----------------------- --------------------------
  **Extension Name**      **Object Type Returned**
  Name                    Query
  Notification            Notification
  Extended Property Set   Extended Property Set
  Equality                EqualityExtension
  Errors                  GErrors
  ----------------------- --------------------------

In addition to these general extensions provided by OriginatingPipe,
each pipe has a unique extension that returns the value of the pipe
interface itself. The extension name is typically the name of the pipe;
for example, to obtain the CSSTransformPipe interface for a GRecordset
produced by that pipe, use the syntax
GetExtension(\"CSSTransformPipe\").

### GRecordset OriginatingPipe-supported Extended Properties

The following extended properties may be retrieved:

  -------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**          **Returned Value**
  Name                       String containing the name of the table upon which the recordset is defined. This may be empty if the recordset is not based directly on a warehouse table.
  GeometryType               Long integer containing the subtype of the geometry field specified by the next property. The values correspond to the GDO geometry types. A special case situation exists where this value is gdbGraphic. This indicates that there are no spatial geometries within the recordset, but there is a graphic geometry (e.g., gdbGraphicsText).
  PrimaryGeometryFieldName   String containing the name of the geometry field that contains the primary or default gdbSpatial field. This string will be empty if the recordset contains no spatial fields.
  Description                String containing a user description of the underlying table.
  -------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### GField OriginatingPipe-supported Extensions

The following extensions may be retrieved:

  ----------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Extension Name**                                                **Object Type Returned**
  ExtendedPropertySet                                               ExtendedPropertySet
  CoordSystem                                                       GRecordset
  Errors                                                            GErrors
  AutoIncrSequence                                                  [AutoIncrSequence](GD_AutoIncrSequence_Interface.htm). Purpose: Allows the client to manage the sequence assigned to the corresponding AutoIncr field.
  [DefaultValueLiteralConversion]{#defaultvalueliteralconversion}   [LiteralConversion](GD_LiteralConversion_Interface.htm). Purpose: Translate the field data value to/from the equivalent string format for default values. Note: For the Access, SQL Server, and OOM data servers, only GField objects with a type of gdbText, gdbMemo, gdbDate, gdbBoolean, gdbSingle, gdbDouble, or gdbCurrency will support this extension.
  [SQLLiteralConversion]{#sqlliteralconversion}                     [LiteralConversion](GD_LiteralConversion_Interface.htm). Purpose: Translate the field data value to/from the equivalent string format for use in an SQL where clause.
  [Picklist]{#picklist}                                             [Picklist](GD_Picklist_Interface.htm). Purpose: Provide picklist information for the field.
  [PicklistMetadata]{#picklistMetadata}                             [PicklistMetadata](GD_PicklistMetadata_Interface.htm). Purpose: Provide picklist information for the field.
  ----------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### GField OriginatingPipe-supported Extended Properties

The following extended properties may be retrieved:

  ------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**   **Returned Value**
  Key                 Boolean value indicating if this field is part of the primary unique key for the recordset. Only applicable to non-geometry fields.
  Format              String containing information about the technique to use to format the value of the field. Refer to [Format Values](GD_Metadata_Paper.htm) for information on the format values. Only applicable to non-geometry fields.
  Type                Short integer containing the type of the field. The value is one of the GDO data types.
  Displayable         Boolean value indicating whether or not the field should be displayed in the user interface. Only applicable to non-geometry fields. Not applicable when the \"Format\" extended property is set to \"General Number.\"
  Precision           Short integer indicating the number of decimal places to display for numeric data. Only applicable to non-geometry fields.
  Description         String containing a user description of the underlying table.
  GeometryType        Long integer corresponding to the SubType of the field. The values corresponds to GDO geometry types. Only applicable to geometry fields.
  GCoordSystemGUID    String value containing the GCoordSystemGUID associated with the field. Only applicable to geometry fields.
  ------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### GRecordset IFCOriginatingPipe-supported Extensions

The following extensions may be retrieved:

  ----------------------- --------------------------
  **Extension Name**      **Object Type Returned**
  Name                    Query
  Notification            Notification
  Extended Property Set   Extended Property Set
  Equality                EqualityExtension
  FilterIterator          FilterIterator
  ----------------------- --------------------------

### GRecordset IFCOriginatingPipe-supported Extended Properties

The following extended properties may be retrieved:

  -------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**          **Returned Value**
  GeometryType               Long integer containing the subtype of the geometry field specified by the next property. The values correspond to the GDO geometry types. A special case situation exists where this value is gdbGraphic. This indicates that there are no spatial geometries within the recordset, but there is a graphic geometry (e.g., gdbGraphicsText).
  PrimaryGeometryFieldName   String containing the name of the geometry field that contains the primary or default gdbSpatial field. This string will be empty if the recordset contains no spatial fields.
  Description                String containing a user description of the underlying table.
  -------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### GField Server-specific Extensions

The following extensions may be retrieved:

  -------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Extension Name**   **Object Type Returned**
  LegendEntry          LegendEntry object, which is populated with legend entry information and style definition information. The data server processes the legend entry information and the symbology information from the native data source. The style definition consists of functional style properties via expressions that reference symbology attributes that are served by the data server. The GeoMedia client treats this legend entry as the default display rule for the geometry field. ***This extension is currently supported by the KML, I/CAD Map, and CAD data servers.***
  -------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### GField Server-specific Extended Properties

The following extended properties may be retrieved:\

  --------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**                 **Returned Value**
  SpatialKeyTableName               Gets or sets the name (string) of the table containing the geometry field to be indexed. Need only be specified on a table created within a database session. Set operation is only applicable to the GField object of a GTableDef object. ***This extended property is currently supported by the Access server.***
  SpatialKeyFieldName               Gets or sets the name (string) of the spatial key field. The set operation is only applicable to a GField object on a GTableDef object. ***This extended property is currently supported by the Access server.***
  Cache                             This read/write, long property applies only to GField objects on a GRecordset. It is used by the client to enhance performance for certain brief operations requiring multiple passes through the entire recordset that are limited to a subset of the GFields. The property value is a count of the client objects that require access to the GField value during the operation. If the cache property is non-zero for one or more GFields, the data server may choose to honor the \"hint.\" The data server should create a cache of all values for all rows of the hinted fields. In effect this is a snapshot of a subset of the fields. While the recordset is in this cached state, the values of GFields for which the value of the cache property is zero cannot be accessed. For this reason the non-cached state should be restored immediately after the operation that required caching is complete. ***The set of data servers that supports this extended property includes ORM and OOM.***
  SinglePass                        Provide hint for optimal processing of recordset in single-pass operations. ***This extended property is currently supported by the OOM server.***
  OriginalField and OriginalTable   Many data servers provide access to data stores that do not conform to GDO naming conventions. These servers are obligated to modify the original non-conformant names so that the exposed names do conform. These read-only, text-valued properties provide an opportunity for the server to expose the original, unmodified names. The OriginalField property communicates the name of the object in the underlying data store corresponding to the attribute exposed by the GField. The OriginalTable property communicates the name of the object in the underlying data store corresponding to the owner of the attribute exposed by the GField. NULL values are not permitted for these properties. If the properties are present on a GField for which the original names are unmodified the property values should expose the unmodified original names.
  Username                          Stores the username information provided by the user during connection time in the connection string of a secured service. The value can be read by any other commands that communicate with secured services. ***The set of data servers that supports this extended property includes WFS, WCS (the value is read by the WMS Raster Engine for issuing a GetCoverage request to a secured URL), and WMS / WMTS (the value is read by the WMS Raster Engine for issuing a GetMap / GetTile request to a secured URL).***
  Password                          Stores the password information provided by the user during connection time in the connection string of a secured service. The value can be read by any other commands that communicate with secured services. ***The set of data servers that supports this extended property includes WFS, WCS (the value is read by the WMS Raster Engine for issuing a GetCoverage request to a secured URL), and WMS / WMTS (the value is read by the WMS Raster Engine for issuing a GetMap / GetTile request to a secured URL).***
  --------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
