# ImportCatalogRecordService Object

### Description

**ImportCatalogRecordService** is used by GeoMedia commands to import
catalog records into a catalog. The major functionality of this service
is the following:

- Imports catalog record from the following exchange formats: GCE
  (GeoMedia Catalog Exchange Format), TXT(FGDC), and XML(FGDC).
- Client can set the **CatalogConnection** object of the catalog to
  which the catalog record is imported.
- Client can set the name of file to be imported and its format as
  properties.
- Client can explicitly specify the log file name into which the import
  status is logged.
- Creates a new catalog record in the catalog while importing the file.
  If a catalog record with same title as specified in the import file
  exists in the destination catalog, an error is generated and the
  import process is aborted.
- Generates log file with the results of the import operation.
