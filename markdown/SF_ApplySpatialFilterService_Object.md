# ApplySpatialFilterService Object

### Description

The **ApplySpatialFilterService** provides public API for performing
spatial filtering of the GeoWorkspace. This service is used by the
**Spatial Filter** command and the **Spatial Filter Reference Features**
command. Any custom command can also use this service to perform spatial
filtering.

**ApplySpatialFilterService** provides the functionality to perform
filtering on spatial data with the provided filter geometry and spatial
operator. It honors and enforces GeoWorkspace-level spatial filtering
conventions used with the framework. The service requires an application
object to be set before filtering.

The service resets the filter geometry and spatial operator on the
following pipes, and then refreshes the document:

- All the **OriginatingPipe** and **ConnectionPipe** objects found in
  the \"Features\" and \"Queries\" query folders.\
- All the **SpatialFilterPipe** objects found in the \"SpatialFilters\"
  query folder.\
- All the **IFCOriginatingPipe** objects found in the \"SpatialModels\"
  query folder.

When the filter is set or reset, the system will do the following:

- Set the spatial filter name, actual geometry, and operator onto the
  **Document.SpatialFilters.Default** property of the **Application**
  and also add it to the **Document.SpatialFilters** collection if
  necessary.\
- For each **Query** in the **Document.QueryFolders
  (\"Features\").Queries** collection:\
  - Examine the **Query.Recordset** property.\
  - If it does not come from **OriginatingPipe** or **ConnectionPipe**,
    skip it.\
  - If the recordset is open, close it. This has the immediate effect of
    closing all recordsets \"downstream\" from this recordset.\
  - Set the new spatial filter geometry and spatial operator. In the
    case of a system filter, the final filter geometry applied to each
    OriginatingPipe or ConnectionPipe will be based on the value of the
    \"SpatialFilter - UseMBR\" Boolean property value in the
    Document.PropertySet. If set to False, the actual geometry stored in
    the SpatialFilters.Default property is used. If set to True, the MBR
    of that geometry is used. The actual geometry must be stored in the
    SpatialFilters collection in all cases, in order to support changes
    in the \"Filter by\" option (MBR/Actual geometry).\
- For each Query in the Document.QueryFolders (\"Queries\").Queries
  collection\
  - Repeat the above steps.
- For each Query in the Document.QueryFolders
  (\"SpatialFilters\").Queries collection\
  - Examine the Query.Recordset property.\
  - If it does not come from SpatialFilterPipe, then skip it\
  - If the recordset is open, then close it.\
  - Set the new spatial filter geometry and spatial operator.\
- For each **Query** in the **Document.QueryFolders
  (\"SpatialModels\").QuerySubFolders.Queries** collection:\
  - Examine the **Query.Recordset** property.\
  - If it does not come from **IFCOriginatingPipe**, skip it.\
  - If the recordset is open, close it. This has the immediate effect of
    closing all recordsets \"downstream\" from this recordset.\
  - Set the new spatial filter geometry and spatial operator. In the
    case of a system filter, the final filter geometry applied to each
    IFCOriginatingPipe will be based on the value of the
    \"SpatialFilter - UseMBR\" Boolean property value in the
    Document.PropertySet. If set to False, the actual geometry stored in
    the SpatialFilters.Default property is used. If set to True, the MBR
    of that geometry is used. The actual geometry must be stored in the
    SpatialFilters collection in all cases, in order to support changes
    in the \"Filter by\" option (MBR/Actual geometry).\
- Use LoadDataService to refresh all necessary displays throughout
  GeoMedia. Not all recordsets closed earlier in the algorithm will
  necessarily be reopened at this step. Any recordset not in current use
  through a legend entry, data window, another open query, etc. will
  remain closed.

No attempt is made to find and process OriginatingPipe or
IFCOriginatingPipe recordsets located elsewhere in the GeoWorkspace,
such as in legend entries of map windows, named legends, or the master
legend; or in data windows. It is assumed that all such recordsets are
standard COM references to the recordsets already stored somewhere in
the Document.QueryFolders collection, and that any which are not, have
been intentionally exempted from this processing (e.g. those found in
the \"ReferenceFeatures\" query folder).

The following table describes what happens to the
Document.SpatialFilters property when a new spatial filter is defined or
a null filter is applied. An important distinction is drawn between
named spatial filters, i.e. those specifically named by the user and
added to the SpatialFilters collection, and system-defined spatial
filters, i.e. those created and managed automatically by the Spatial
Filter command. The latter come and go at will, but user-named spatial
filters must not be created, changed, or deleted without user
involvement.

The columns in the table have the following meaning:

- Active Filter Type - this is determined by examining
  Document.SpatialFilters.Default. If set to a SpatialFilter object
  then, this column indicates either \"Named\" or \"System\" depending
  on whether the SpatialFilter.Name property matches one of the
  system-defined filter type names. If null, this column indicates
  \"None\". An important special case exists for any pre-6.0
  GeoWorkspace.\
- Action - indicates whether the user has defined a new system filter,
  selected a new named filter, or chosen to remove the active spatial
  filter.\
- SpatialFilters Collection - describes any manipulation to the contents
  of this collection (additions or removals).\
- SpatialFilters.Default property - describes any manipulation to this
  SpatialFilter object representing the active filter.

  ------------------------ ----------------- --------------------------------------------------------------------------------------- -----------------------------------------------------
  **Active Filter Type**   **User Action**   **SpatialFilters Collection**                                                           **SpatialFilters.Default property**
  None                     Define (system)   Add the newly defined spatial filter to the collection using the system-defined name.   Set the property to the defined spatial filter.
  None                     Select (named)    No action.                                                                              Set the property to the named spatial filter.
  None                     Remove            Not applicable, no action.                                                              Not applicable, no action.
  System                   Define (system)   No action.                                                                              Reset the name (if needed) and geometry properties.
  System                   Select (named)    Remove the system-defined spatial filter from the collection.                           Set the property to the named spatial filter.
  System                   Remove            Remove the system-defined spatial filter from the collection.                           Set the property to nothing.
  Named                    Define (system)   Add the newly defined spatial filter to the collection using the system-defined name.   Set the property to the defined spatial filter.
  Named                    Select (named)    No action.                                                                              Set the property to the named spatial filter.
  Named                    Remove            No action.                                                                              Set the property to nothing.
  ------------------------ ----------------- --------------------------------------------------------------------------------------- -----------------------------------------------------

**Inputs:**\
The spatial filter name, geometry, and spatial operator.

**Result:**\
Performs spatial filtering and refreshes the Document.

### Remarks

This object overwrites a named spatial filter definition in the
**Document.SpatialFilters** collection in all cases in which the given
**.SpatialFilterName** matches that of an existing named spatial filter
in that collection.
