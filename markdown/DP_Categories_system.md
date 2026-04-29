# Categories - Object Model and Persistence

The Categories system is based on the **QueryFolder** object. A query
folder can contain queries and more query folders/sub-folders. The
QueryFolder emulates a file system, where queries are synonymous to
files, while QueryFolder/QuerySubFolder are synonymous to directories.
The following points outline the Categories system:

Where is the category definition stored?

- A *Categories* query folder is created off of
  **Document.QueryFolders**.
- This query folder in turn has subfolders that represent individual
  categories, and each such category subfolder may in turn have
  sub-categories.

How are feature classes and queries assigned to categories? What
mechanism should be used to support the *Aliasing* ?

- When a feature class or a query is assigned to a category, the system
  can obtain its **Query** object. For a feature class, it is the *Name*
  extension from the **OriginatingPipe**, and is available in the
  *Features* QueryFolder. The query object for a query is available in
  the *Queries* QueryFolder.

  The *Features* query folder is an existing query folder (available in
  **Document.QueryFolder**) and currently holds queries of only those
  feature classes that have been already referenced in the GeoWorkspace.
  So if the feature class selected by the user to categorize has not yet
  been referenced in the GeoWorkspace, its corresponding Query object
  will not be available in the *Features* query folder. In such cases,
  the **OriginatingPipe** will be created for this feature class, the
  *Name* extension (Query object) will be extracted from the output
  recordset, and it will be attached to the *Features* query folder
  first. The same is used further for categorization.

- Create a new instance of **SchemaProjectionPipe** (SPP) and set the
  Feature class or Query recordset as input on this pipe.

- Get the **Query** object from the SPP output recordset (*Name*
  extension) and save it in the assigned category
  QueryFolder/QuerySubFolder.

- Default the new query name to be the same as the incoming Feature
  class/Query name, but let the user override it (aliasing). By default,
  let the SPP pass the entire input recordset through "as is", but let
  the user eliminate attributes, rename them, and reorder them (click an
  Attributes... button to invoke the standard SchemaProjectionDialog).

  The SPP indirection is needed for new "Query" objects. (Each pipe
  supports only one query object, So the existing OriginatingPipe cannot
  obtain it.) New query objects are needed to support aliasing. Creating
  a new SPP for each feature for each categorization attempt also allows
  the user to have multiple aliases for the same feature class or query.
