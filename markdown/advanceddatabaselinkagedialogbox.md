### Advanced Database Linkage Dialog {#t121468 .heading3}

Use the **Advanced Database Linkage** dialog to specify the database
linkage options when you want the CAD server to serve up attribute data
from a database. Define what characteristic(s) of the elements in the
map file the CAD server is to use to define the database
linkages. Enabled only when a feature class exists with the database
linkages.

### Dialog Options {#dialog-options .heading3}

**Select graphic to database table linkage**

**Graphic Attribute Name -** Displays a list of the available graphic
attributes. Click the checkbox to specify what graphic attribute has to
be used to define the graphic-to-database-table linkages.
**EntityNumber** is the default for MicroStation (IGDS) template.

**Database Scanner Attribute Name -** Displays a list of the available
database scanner attributes. Change the name if it is different from the
column name in your database. For example, **OccurrenceNumber** is
associated with the **MSLINK** column by default in the **Graphic to
database row linkage** group (for MicroStation- IGDS template). If your
database column name is different, you must edit the **Database Scanner
Attribute Name** to match your database.

**Select graphic to database row linkage**

**Graphic Attribute Name -** Displays a list of the available graphic
attributes. Click the checkbox to specify what graphic attribute has to
be used to define the graphic-to-database-row linkages.
**OccurrenceNumber** is the default for MicroStation (IGDS) template.

**Database Scanner Attribute Name -** Displays a list of the available
database scanner attributes. Change the name if it is different from the
column name in your database. For example, **OccurrenceNumber** is
associated with the **MSLINK** column by default in the **Graphic to
database row linkage** group (for MicroStation- IGDS template). If your
database column name is different, you must edit the **Database Scanner
Attribute Name** to match your database.

**OK -** Saves your changes and closes the dialog.

**Cancel -** Closes the dialog without saving your changes.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For .csd files based on the
MicroStation V7 template, the **Database Scanner Attribute Name**, for
both graphic to table linkage (typically **EntityNumber**), and graphic
to row linkage (typically **MSLINK**) must be referenced in the database
table MSCATALOG.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define CAD Server Schema File                        |
| Utility](121424.htm){target="_self"}                                  |
|                                                                       |
| [Define CAD Server Schema                                             |
| File](defcsdcadserversetuputility.htm){target="_self"}                |
|                                                                       |
| [Running Define CAD Server Schema                                     |
| File](defcsdrunningthecadserversetuputi.htm){target="_self"}          |
|                                                                       |
| [CAD Server Definition                                                |
| Workflow](defcsdcadserverdefinitionworkflow.htm){target="_self"}      |
|                                                                       |
| [Menus](menus.htm){target="_self"}                                    |
|                                                                       |
| [Define CAD Server Schema File                                        |
| Dialog](definecadserverschemafiledialogbox.htm){target="_self"}       |
|                                                                       |
| [Select Map Files                                                     |
| Dialog](selectmapfilesdialogbox.htm){target="_self"}                  |
|                                                                       |
| [Select Coordinate System Files                                       |
| Dialog](selectcoordinatesystemfilesdialogbox.htm){target="_self"}     |
|                                                                       |
| [Define Feature Class                                                 |
| Dialog](definefeatureclassdialogbox.htm){target="_self"}              |
|                                                                       |
| [New (Feature Class Definition)                                       |
| Dialog](newfeatureclassdefinitiondialogbox.htm){target="_self"}       |
|                                                                       |
| [Edit Coordinate System to Map Associations                           |
| Dialog](editcoordsystomapassdb.htm){target="_self"}                   |
|                                                                       |
| [Edit Coordinate System to Feature Class Associations                 |
| Dialog](editcoordsystofeaclassdb.htm){target="_self"}                 |
|                                                                       |
| [Edit Feature Class to Map Associations                               |
| Dialog](editfeacltomapassdbhtm.htm){target="_self"}                   |
|                                                                       |
| [Specify Connection Parameters                                        |
| Dialog](specifyconnectionparametersdialogbox.htm){target="_self"}     |
|                                                                       |
| [Primary Unique Key                                                   |
| Dialog](primaryuniquekeydialogbox.htm){target="_self"}                |
|                                                                       |
| [Update Map MBRs Dialog](updatemapmbrsdialogbox.htm){target="_self"}  |
|                                                                       |
| [.INI File](inifile.htm){target="_self"}                              |
|                                                                       |
| [Appendix](121470.htm){target="_self"}                                |
|                                                                       |
| [About Hexagon](573725_3.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_2.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
