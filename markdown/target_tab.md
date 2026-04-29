###### Target Tab {#t342941 .heading6}

This tab lets you select the output type and specific target for the
transformed data.  The output type can be either a read-write GDO
warehouse or a supported export format.

To output a read-write GDO warehouse, select **Output to database**, and
then select the connection, using the **New Connection** button to
create a connection.  An associated **Commit interval** can be
specified, along with an option to clear existing tables before
transforming.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}

- In the **Connection type** field of the **New Connection** dialog box,
  read-only as well as read-write data servers are displayed.  However,
  you can use only read-write data servers in Schema Remodeler.
- If your target is an SQL Server database and the tables already exist
  in that database, you must first turn off autoincrement (set the
  Identity flag to No) for any columns in those existing tables.
   Otherwise, the data will not map correctly for those tables.  After
  the data is mapped successfully upon executing Schema Remodeler, you
  can turn autoincrement back on (set the Identify flag to Yes) for the
  applicable columns.

To output a supported export format, select **Export to file** and
specify the export format, coordinate system file, and output folder for
the export files.

![exclamation_point_icon](769380.png){#f769380_1
.embeddedgiffiletemplate height="32" width="32" vspace="0" hspace="0"
align="bottom" border="0"} If your output type is **Export to file**,
you must select a coordinate system file.

### Tab Options {#tab-options .heading3}

**Output to database**

Lets you select a GDO database connection as the target.

**Connection**

Displays the successfully defined target connection.  It is empty if no
target connection is defined.

**New Connection**

Invokes the **New Connection** dialog box to let you define the target
connection type and parameters.

**Type**

The type of database used in the connection, which is the ProgID of a
particular GDatabase implementation (GDO Server). An example is
*Access.GDatabase*.

**Warehouse**

The location (full path) of the warehouse.

**Commit interval**

Let you specify the number of records to transform and to commit at one
time.  The default is 500.  If the commit fails on any batch of records,
the previously written records are retained, but the current batch is
rolled back, and errors are logged in the log file.  The commit interval
only applies when outputting directly to a read-write GDO warehouse.

**Clear all existing records in target tables**

This check box lets you delete any existing records in the target table
before transforming the source data.   Leaving the box unchecked causes
the newly transformed records to be appended to the existing table?s
records if duplicate records do not exist.

![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} If you have a large
number of records in a SQL Server or an Access database, it may be
preferable for performance reasons to clear the records directly from
the database before executing Schema Remodeler.

**Export to file**

Lets you select an export file type as the target destination.

**Export formats**

Lets you select the format for the target data.  The supported export
formats are **AutoCAD**, **MapInfo Interchange Format**, **MicroStation
7**, **MicroStation V8**, **Oracle Object Model**, **Shapefile**, or
**SQL Server**.  The default export format is MicroStation 7.

**Coordinate System File** and **Browse**

Required field that lets you select a coordinate system file for the
target export.  You can select from files of type .*csf* or .*dgn*.  The
default coordinate system file is *seedgeo.dgn* which is delivered by
GeoMedia Professional in its *program files* *Template\\ExportToDgn*
directory.

**Export folder and Browse**

Lets you define the directory to contain the exported files.

**Clear existing files before export**

This check box lets you delete all the records from any existing export
files before exporting.
