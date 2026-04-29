# What's New for Version 16.8

The following changes have been made for this release:

- #### Coordinate Systems

  The CRS Name has been added to the coordinate system object.

  #### Data Servers

  The MapInfo, KML and ArcView data servers now support the
  gdbIndexIntersect spatial operator.

  #### Picklists

  There is a minor change to the picklist object to make sure the
  picklist values returned are ordered.

  #### PipeTraversal Object

  A new object has been exposed from the GRecordset Extension method
  called PipeTraversal that allows users to get the name of the pipe
  that created the recordset along with a list of input recordsets or
  originating recordsets.

  #### PublishToCanvasService

  The service exposes support for the Altitude mode when publishing KML
  content.

  #### GeoMedia Objects

  The DefaultJCache entry is now defined when GeoMedia Objects is
  installed.

  Refer to the Developer Impacts section for more information on API
  changes.

# What's New for Version 16.7

The following changes have been made for this release:

- #### Picklists

  Public API is now provided for retrieving picklist information for an
  attribute GField of a GRecordset served through OriginatingPipe.

  - A new "Picklist" extension on the GField returns a Picklist
    interface that can return the set of valid values for the field,
    convert between a picklist value and description and vice versa, and
    more.
  - A new "PicklistMetadata" extension on the GField returns a
    PicklistMetadata interface that can provide the full definition of
    the picklist including source connection, table, and fields.

  Picklist definitions for GFields are now conveyed through queries and
  categories and are therefore available for use throughout the product
  not solely when working with feature classes.

  The export services of ExportToSQLServerService and
  ExportToOracleObjectService provide the ability to get back the
  picklist table names that were exported.

  The OutputToTableService supports outputting of picklist metadata for
  each field of the feature class being exported. Reference the object
  for details and limitations of the output process.

  #### Coordinate Systems

  Added API for returning the storage to height scale value for a
  coordinate system using the new property of StorageToHeightScale. In
  the .NET API not only was the StorageToHeightScale property added but
  also two methods of GetEPSGECRSCode and FromEPSGCRSCode for moving
  from EPSG code to coordinate system object and vice versa.

  #### Warehouse Connections

  Additional optional properties have been added for WFS connections in
  the ConnectInfo property of the Connection object.

  #### GeoMedia

  A map viewing tracker command is automatically launched at startup and
  runs continuously during the GeoMedia session. Its job is to interpret
  mouse wheel (middle mouse button) events in order to provide a
  built-in zoom and pan capability during the lifetime of all modeless
  commands. This behavior may be turned on and off through API. For more
  information, see the discussion on modeless commands in the help topic
  "Command Classification" in the GeoMedia Command Wizard Help.

  In the GeoMedia Automation section, under Framework Automation, four
  new events have been added to the Application object,
  BeforeCustomRibbonSave, AfterCustomRibbonSave,
  OverrideCustomRibbonLoad, and OverrideCustomRibbonReset.

  #### Managing Data Transactions

  In the Managing Data Transactions Automation section, updates have
  been made to the GTM Package object for the location from which you
  copy the files to install the GTM Package object.

# What's New for Version 16.6

The following changes have been made for this release:

- GeoMedia has been upgraded to use of Visual Studio 2017. See the
  Developer Impacts section for more details.
- Within the GeoMedia object model, the Document object is parent to a
  QueryFolder object that in turn is parent to a large hierarchy of
  query folders and queries within the GeoWorkspace. This top-level
  QueryFolder object now fires events which allow a listener to be kept
  aware of additions, removals, and changes occurring in query folders
  and queries. Both "before" and "after" events are fired for each
  addition, removal, or change, which permits an application to
  intercept and deny any such activity if needed. These changes are
  recorded in the Database Pipes Automation section, and it includes
  twelve new events that have been added to the QueryFolder object.
- The library object can be created using a GeoPackage database. Little
  documentation is noted on this, so be aware of its availability.
- The Coordinate Reference System (CRS) code has added support for new
  EPSG codes as we have updated from version 9.0 to version 9.7 of the
  EPSG Geodesy Dataset. As a result of this, support for 373 new EPSG
  codes have been added.
- The Excel data server provides access to tabular, nongraphic data
  stored in Excel spreadsheets (XLSX, XLS) and structured text files
  (CSV, TXT). Each text file is served as a warehouse connection with a
  single feature class, while each spreadsheet is served with feature
  classes for each sheet and each named range. The feature classes are
  read-only and have no primary key. To use this data server a new
  Connection.Type value has been added "Excel.GDatabase".
- A new style property called BandAssignments is available at the API
  level for the StyleProperties of a StyleDefinition of type Image
  Style. It takes as input a comma-delimited string indicating band
  numbers to be assigned to Red, Green, and Blue in that order. This
  style property may be assigned an expression for attribute-based
  symbology.
- A new style type (Dash Line Style) has been created for the style
  definition object to be used on linear geometries (including area
  boundaries) as an alternative to the current Simple Line Style and
  Pattern Line Style. It permits the definition of any number of dashes,
  and any number of symbols, each with their own position/length,
  styling, and offset from the geometry, and renders them in such a way
  as to keep them synchronized with one another. This overcomes a
  historic limitation with combining dashes (via Simple Line Style) and
  symbols (via Pattern Line Style) within a style collection, which
  allows the dashes and symbols to get out of synchronization with one
  another as they are rendered independently.
- New .NET command base classes have been added in support of a new
  command wizard and to simplify the creation of new commands. Look for
  information on "Command Base Classes". As noted above, there is a new
  command wizard which is delivered in the product Wizard folder. If the
  appropriate Visual Studio is loaded on the system, a developer can
  invoke the wizard file (file with a .vsix extension). Invoking the
  file will install the wizard into Visual Studio making it available
  under the Tools menu.
- In the GDO Automation section, under Extensions & Extended Properties,
  three new properties have been added to the ExecuteSQL section.
- In the Client Support Automation section, two new events each have
  been added to the Connection and Connections objects. This was done to
  support the ability to rename a Connection object without having to
  close it.
- Two new expression-based rule classes are now provided. The "Feature
  Expression" rule class can be applied to a Feature Class and the
  "Association Expression" rule class can be applied to an Association
  Role Class. Any expression of the sort used with functional
  attributes, functional styles, and functional tooltips may be used now
  to generate functional rules for these two rule classes. The
  expression for any such rule must evaluate to a Boolean (true or
  false) value, with true indicating that the feature or association is
  valid, and false indicating that it is invalid.
- Most data capture commands in the GeoMedia Professional tier invoke an
  operation that permits customization by an application developer. When
  working with an AFM warehouse, event handlers assigned to each
  operation are fired when the command does its processing. With 16.5
  this was true only for commands which operate on a single originating
  recordset. Now, commands such as Merge Features, which can operate on
  multiple originating recordsets, also fire the event handlers
  associated with their operations, doing so for the feature class which
  contributes the identity of the recordset. This permits customization
  of these types of operations.

# What's New for Version 16.5 Update 2

The following changes have been made for this release:

- The documentation for the WFS (Read-write) data server has been
  updated to correspond with the new version, called the WFS-T data
  server. In the Client Support Automation section, see the
  **Connection.Type**, **Connection.Location**, and
  **Connection.ConnectInfo** properties for more information on the data
  server.

# What\'s New for Version 16.5

The following changes have been made for this release:

- The documentation for the new GeoPackage (Read-Write) data server has
  been added. The documentation has been added for six data servers:
  G/Technology, Object Space, Oracle Object LTT (Read-Write), PostGIS
  (Read-Write), SQL Server Spatial (Read-Write), and VPF. The
  documentation for the GML and WFS data servers has been updated to
  correspond with the new versions of these data servers. In the Client
  Support Automation section, see the **Connection.Type**,
  **Connection.Location**, and **Connection.ConnectInfo** properties for
  more information on the data servers.
- In the Services Automation section, the **DisableModificationLogging**
  property has been updated.
- In the GeoMedia Automation section, the **InvokeCommand** method has
  been updated.
- The [Developer Impacts](DeveloperImpacts.htm) topic has been updated
  with a new section for this release.
- The path C:\\Program Files (x86)\\Intergraph\\GeoMedia
  Professional\\Program has been changed to C:\\Program Files
  (x86)\\Hexagon\\GeoMedia Professional\\Program.
- The path C:\\Program Files (x86)\\Common
  Files\\Intergraph\\CoordSystems\\Program has been changed to
  C:\\Program Files (x86)\\Common
  Files\\Intergraph\\GeoMedia\\Program\\PrivateAssemblies.

**Note:** This document describes the GeoMedia Professional, GeoMedia
Advantage, GeoMedia Essentials, and GeoMedia Object products.
Differences in functionality between the products are noted as
appropriate. See the
[Overview](Note%20on%20References%20to%20Framework.htm) for a list of
these differences between the products.

# What\'s New for Version 16.00.01

The following changes have been made for this release:

- In the Services Automation section, the **DisableTransactions**
  property has been added to the **OutputToTableService** object to let
  you disable transaction processing in this service.
- In the Advanced Feature Models section, a new object,
  **AFMConvertService**, has been added to provide an interface for
  converting a standard GeoMedia warehouse to a database with Advanced
  Feature Model.

# What\'s New for Version 16.00.00

The following changes have been made for this release:

- With the 16.00 release, we no longer ask the .NET commands/components
  to use Marshal.FinalReleaseComObject or Marshal.ReleaseComObject.
  Microsoft could not clearly define the behavior of these methods and
  as a result we were experiencing over releasing of underlying COM
  objects in certain scenarios. We have resolved the need for this call
  within the product and as such ask that you stop calling these methods
  for improved product quality.
- A section on Event Processing has been added to the Overview section
  for .NET programmers who program against the GeoMedia Objects using
  events.
- In the GeoMedia Automation section, for the **Application object**,
  the **ActiveCommandProgId** property, the **GetCommandProperties**
  method, and the **BeforeCommandActivated**, **BeforeWindowNew**, and
  **AfterWindowNew** events have been added.
- In the Client Support Automation section, the connection information
  for the new data server, WMTS, has been added to the **Connection**
  object (in the **Type**, **Location**, and **ConnectInfo**
  properties).
- The following data servers are no longer supported: MGE, FRAMME,
  ArcInfo, and GeoGraphics.

# What\'s New for Version 15.00.01

The following changes have been in place since this release:

- In the Services Automation section, under PickQuick Dialog Automation
  \> Objects, the **Intergraph.GeoMedia.GMControls Namespace** section
  has been added.
- In the Data View Automation section, the **BeforeSetRecordset** event
  has been added, which fires when a recordset is set on the Dataview
  control through the **SetRecordset** method.
- In the Pipe Automation section, the Spatial Query
  command/SpatialSubsetPipe do not support the \"Nearest To\" operator,
  which is specific to the Aggregation Command/AggregationPipe. The
  topic for the SpatialOperator property of the SpatialSubsetPipe
  reflects this.

# Changes since Version 2015

The following changes have been in place since the Version 2015 release:

- A topic on Developer Impacts has been added to the Overview.
- In the Map Viewing Automation section, the Bar Chart Style Properties,
  Gradient Fill Style Properties, and Pie Chart style Properties have
  been added to the Primitive Style Types.
- In the Data Export and Advanced Automation section,the
  **ExportToFGDBService** object has been added.
- Two new sections have been added: Coordinate Systems .NET API, and
  Coordinate System Dialog Control .NET API. Support for the Coordinate
  System Services Automation is being phased out in favor of the .NET
  API.
- In the Controls Automation section, under Properties Automation \>
  GMProperties \> Objects, the Intergraph PropertiesControl API section
  has been added.
- In the Client Support Automation section, two new properties and one
  new method have been added to the **Connection** object: the
  **FeatureCacheEnabled** and **FeatureCacheLocation** properties, and
  the **ClearFeatureCache** method.
- In the Services Automation section, two new properties have been added
  to the **NewConnectionDialog** object:
  **AdvancedFeatureModelVisible**, and **FeatureCachingVisible**.
- In the Data Export and Advanced Automation section, the
  **ExportToAutoCADService.OutputFileVersion** property has been updated
  to include the AutoCAD 2010 and 2013 versions.
- Removed references to the MGDM data server, as this data server is no
  longer supported.
- In the Advanced Feature Models Automation section, The property
  **PropertiesClass** has been changed to **PropertiesClassClass**. To
  maintain your code in previous versions and going forward, you could
  change: If TypeName(objParentObject) = \"PropertiesClass\" Then to the
  following: If TypeName(objParentObject) = \"PropertiesClass\" or
  TypeName(objParentObject) = \"PropertiesClassClass\" Then.
- The path C:\\Program Files (x86)\\Intergraph\\GeoMedia
  Professional\\Program has been changed to C:\\Program Files
  (x86)\\Hexagon\\GeoMedia Professional\\Program.
- The path C:\\Program Files (x86)\\Common
  Files\\Intergraph\\CoordSystems\\Program is no longer used.

# Changes since Version 2014

The following changes have been in place since the Version 2014 release:

- The GeoMedia Customization - Ribbon Bar Customization for Developers
  document has been included in the developer documentation set to
  describe how developers can customize the GeoMedia Ribbon bar
  interface to deploy Add-on products. This document is included on the
  Start menu under Intergraph GeoMedia Desktop 2014 \> Developer
  Documentation \> GeoMedia.
- The Building on the GeoMedia Engine and GeoMedia Command Wizard Help
  have been updated to address the GeoMedia ribbon bar interface.
- The File Geodatabase Read-Only and File Geodatabase Read-Write data
  servers have been added. Connection information can be found in Client
  Support Automation \> Connection Automation \> Properties \>
  **ConnectInfo**, **Location**, and **Type**.
- The Advanced Feature Models Automation section has been added to
  incorporate the former GeoMedia PublicWorks Object Reference into this
  document.
- The Data Integration and Validation Automation section has been added
  to incorporate the former GeoMedia Fusion Object Reference into this
  document.
- The Managing Data Transactions Automation section has been added to
  incorporate the former GeoMedia Transaction Manager Object Reference
  into this document.
- The Grid Analysis Automation section has been added to incorporate the
  former GeoMedia Grid Object Reference into this document.
- The Grid Analysis SDK section has been added for the creation or
  customization of high-performance and scalable grid-based
  applications.
- The **GMDataview.ColumnSorted** event has been added.

# Changes since Version 2013

The following changes have been in place since the Version 2013 release:

## General Items

Existing VB6 application commands should work with GeoMedia 2013. Since
GeoMedia 2013 has been recompiled using Visual Studio 2010 and uses .NET
4.0, it is recommended that existing .NET (VB.NET, C++/C#) application
commands be rebuilt with Visual Studio 2010.

## Starting and Delivering GeoMedia Applications

The following changes have been made for this release:

### Starting GeoMedia.exe from a command prompt window

To start GeoMedia from the command prompt window or with cmd.exe, type
`start geomedia.exe`\
\
You also have the option to add the new GeoMedia paths to the System
Path Environment variable to be able to start GeoMedia as before, that
is, with just typing `geomedia.exe` in a command prompt window or with
cmd.exe. The paths that must be added to the System Path Environment
variable are the App Paths for the product, as follows (note that the
program files folder path does not include *(x86)* if the product is
installed on a 32-bit machine):

` C:\Program Files (x86)\Common Files\Intergraph\GeoMedia\Program;`\
`C:\Program Files (x86)\Common Files\Intergraph;`\
`C:\Program Files (x86)\Common Files\Intergraph\GeoMedia\Program\PrivateAssemblies;`\
`C:\Program Files (x86)\Hexagon\GeoMedia Professional\Program;`\

Where C is the delivery drive. If you deliver the product to any other
drive, then you should use that drive letter in the path.

For applications that run GeoMedia executables by using CreateProcess(),
they may need to use another alternative, such as ShellExecuteEx(). See
[http://msdn.microsoft.com/en-us/library/ee872121(v=VS.85).aspx](http://msdn.microsoft.com/en-us/library/ee872121(v=VS.85).aspx){target="_blank"}
for more information.

### Delivering GeoMedia Applications

With GeoMedia 2013, current Microsoft Delivery conventions have been
implemented. This impacts customers with custom applications. For any
custom applications on a machine, an appropriate key will need to be
added for the custom application under the Microsoft Windows App Paths
registry key:

`[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\]`

The applications need to set their App Path registry entries in order to
find the appropriate (non-COM) components such as CFCachename.dll. For
example, mypgrogram.exe running with GeoMedia Professional should have
the following (note that the program files folder path does not include
*(x86)* if the product is installed on a 32-bit machine):

` [HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\myprogram.exe] @="C:\\Program Files (x86)\\Intergraph\\GeoMedia Professional\\Program\\myprogram.exe" "Path"=";C:\\Program Files (x86)\\Common Files\\Intergraph\\GeoMedia\\Program;C:\\Program Files (x86)\\Common Files\\Intergraph\\CoordSystems\\Program;C:\\Program Files (x86)\\Intergraph\\GeoMedia Professional\\Program;" `\
\
Since CFRedir.dll is no longer delivered or used with GeoMedia 2013,
each application is now responsible for indicating where to find its
required components by using the App Path Registry Entries. In the
example registry entry shown above, `myprogram.exe` would need to be
replaced with the name of the custom application executable file.

## Building Custom Command DLLs

**Note:** This section applies to GeoMedia desktop products such as
GeoMedia Professional.

In order to be able to build and compile Custom Command DLLs with
GeoMedia 2013, you will need to add the new GeoMedia paths to the System
Path Environment variable.

The paths that must be added to the System Path Environment variable are
the App Paths for the product, as follows (note that the program files
folder path does not include *(x86)* if the product is installed on a
32-bit machine):

` C:\Program Files (x86)\Common Files\Intergraph\GeoMedia\Program;`\
`C:\Program Files (x86)\Common Files\Intergraph;`\
`C:\Program Files (x86)\Common Files\Intergraph\GeoMedia\Program\PrivateAssemblies`\
`C:\Program Files (x86)\Hexagon\GeoMedia Professional\Program;`\

Where C is the delivery drive. If you deliver the product to any other
drive, then you should use that drive letter in the path.

## Generating Custom Applications and Generating Custom Commands outside of the GeoMedia Command Wizard

The **Embed Interop Types** property for GeoMedia PIAs should be set to
False. The **Embed Interop Types** property is new in .NET 4.0 and by
default for any assembly is set to True, which causes the GeoMedia
Automation project build errors. For example, if this property is set to
True, the following error is displayed for PView:

*A reference was created to embedded interop assembly
\'c:\\Windows\\assembly\\GAC\\stdole\\7.0.3300.0\_\_b03f5f7f11d50a3a\\stdole.dll\'
because of an indirect reference to that assembly created by assembly
\'C:\\Windows\\Microsoft.NET\\assembly\\GAC_MSIL\\PView_tlb\\v4.0_6.0.0.0\_\_9ed92a685a4e3166\\PView_tlb.dll\'.
Consider changing the \'Embed Interop Types\' property on either
assembly.*

To avoid errors such as this one, it is recommended that you add
references to the related assemblies and set Embed Interop Types to
False (avoiding the indirect error).

To set the property, in the .NET Solution Explorer Window, open
"References" under the project and click on the reference in question
and select to view the properties. The properties window has a property
named Embed Interop Types. Right click on the field and select False if
the value is set to True.

![](WM_embed_interop_types.png){vsspace="0" hsspace="0" border="0"}

**Note**: This section applies only to custom applications and to custom
commands that are generated outside the context of the GeoMedia Command
Wizard, as the GeoMedia Command Wizard generates projects with Embed
Interop Types set to False.

## Note for Command Manager (PCmdMgr1.dll) Users

**Note:** If, for example, you are using the GeoMedia Command Wizard to
edit or delete a command, it is recommended that you review this
section.

The GeoMedia Command Wizard uses the Command Manager (PCmdMgr1.dll) to
get the count and details of the user/application commands installed on
the system. It calls the **Initialize** method of the Command Manager.
In this method, the Command Manager looks for the GMCmdMgr.dat file in
the following locations:

1.  The location from where PCmdMgr1.dll is loaded
2.  The location of the current process, that is, the Visual studio or
    VB6 location

For this release, the *GMCmdMgr.dat* file is delivered in *C:\\Program
Files (x86)\\Hexagon\\GeoMedia Professional\\Program*, which is a
different location from where PCmdMgr1.dll is located (for example,
*C:\\Program Files (x86)\\Common Files\\Intergraph\\GeoMedia\\Program*).
To avoid getting an error because the *GMCmdMgr.dat* file cannot be
found, it is recommended that you copy the *GMCmdMgr.dat* file to the
location of PCmdMgr1.dll (for example, *C:\\Program Files (x86)\\Common
Files\\Intergraph\\GeoMedia\\Program*).
