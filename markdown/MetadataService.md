# MetadataService

**MetadataService** sets and retrieves feature class definition
information to supplement the GDO **Tabledef** object.

**Typelib:** PService     **ProgID:** GMService.MetadataService

+-------------------------------------------------+------------+------+
| [Properties: ]{style="font-weight: bold;"}      |            |      |
+-------------------------------------------------+------------+------+
| AttributePropertiesTableName                    | String     | r    |
+-------------------------------------------------+------------+------+
| Connection                                      | Object     | r/w  |
+-------------------------------------------------+------------+------+
| Database                                        | Object     | r    |
+-------------------------------------------------+------------+------+
| FieldLookupTableName                            | String     | r    |
+-------------------------------------------------+------------+------+
| GeometryPropertiesTableName                     | String     | r    |
+-------------------------------------------------+------------+------+
| MetadataTableName                               | String     | r    |
+-------------------------------------------------+------------+------+
| TableName                                       | String     | r/w  |
+-------------------------------------------------+------------+------+

 

+------------------------------------------+---------------------------------+
| [Methods:]{style="font-weight: bold;"}   |                                 |
+------------------------------------------+---------------------------------+
| AddFieldMetadata                         | \[in\] Object Properties        |
+------------------------------------------+---------------------------------+
| AddTableMetadata                         | \[in\] Object Properties        |
+------------------------------------------+---------------------------------+
| DeleteFieldMetadata                      | \[in\] String Fieldname         |
+------------------------------------------+---------------------------------+
| DeleteTableMetadata                      |                                 |
+------------------------------------------+---------------------------------+
| GetBooleanFormats                        | \[out\] Variant vBoleanFormats  |
+------------------------------------------+---------------------------------+
| GetCoordSystemObject                     | \[in\] String CSGUID,\          |
|                                          | \[in\] Object CoordSystem       |
+------------------------------------------+---------------------------------+
| GetCoordSystemRecordset                  | \[in\] String GSGUID,\          |
|                                          | \[in\] GRecordset GRecordset    |
+------------------------------------------+---------------------------------+
| GetEssentiallyIdenticalCoordSystemObject | \[in\] CoordSystem              |
|                                          | InputCoordSystem,\              |
|                                          | \[in\] CoordSystem              |
|                                          | OutputCoordSystem               |
+------------------------------------------+---------------------------------+
| GetFieldMetadata                         | \[in\] Object Properties        |
+------------------------------------------+---------------------------------+
| GetFields                                | \[in\] Long lFieldMask,\        |
|                                          | \[in,out\] Variant vFields      |
+------------------------------------------+---------------------------------+
| GetSQLOperators                          | \[out\] Variant vSQLOperators   |
+------------------------------------------+---------------------------------+
| GetTableMetadata                         | \[in\] Object Properties        |
+------------------------------------------+---------------------------------+
| GetTables                                | \[in\] Long lTableMask,\        |
|                                          | \[in,out\] Variant vTables      |
+------------------------------------------+---------------------------------+
| SetCoordSystemObject                     | \[in\] String CSGUID,\          |
|                                          | \[in\] CoordSystem CoordSystem  |
+------------------------------------------+---------------------------------+
| SetFieldMetadata                         | \[in\] Object Properties        |
+------------------------------------------+---------------------------------+
| SetTableMetadata                         | \[in\] Object Properties        |
+------------------------------------------+---------------------------------+
| VerifyMetadata                           |                                 |
+------------------------------------------+---------------------------------+
