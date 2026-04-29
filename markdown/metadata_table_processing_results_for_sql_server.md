#### Metadata Table Processing Results for SQL Server {#t121394 .heading4}

The utility will perform one or more of the following operations
depending on the state of the metadata:

- Creates the following GeoMedia, GDO, and server specific metadata
  tables.

Client

GFeatures

FieldLookup

Attribute Properties

GeometryProperties

GQueueBase

GQueue

GPickLists

GDO

GAliasTable

GCoordSystem

ModifiedTables (view)

ModificationLog

SQL Server

GParameters

GFieldMapping

IndexColumns

GTileIndexes

- Populates the GAliasTable with entries for all the created tables.
- Sets initial default values in the GParameters table.

These tables are required before GeoMedia can read the schema or write
data to the schema.
