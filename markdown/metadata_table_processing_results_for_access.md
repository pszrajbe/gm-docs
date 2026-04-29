#### Metadata Table Processing Results for Access {#t121389 .heading4}

The utility will perform one or more of the following operations
depending on the state of the metadata:

- Creates the following GeoMedia, GDO, and server specific metadata.

Client

GFeatures

FieldLookup

Attribute Properties

GeometryProperties

GSQLOperatorTable

GDO

GAliasTable

GCoordSystem

ModifiedTables

ModificationLog

- Populates the GAliasTable with entries for all the created tables.

This operation is not required for Access warehouses created through the
GeoMedia interface. Metadata would be required if existing warehouses
were created by other applications.
