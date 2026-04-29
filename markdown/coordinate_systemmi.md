#### COORDINATE SYSTEM (MapInfo) {#t132384 .heading4}

In order for MapInfo data to align properly with other data, it must
expose a coordinate system. The MapInfo tables in a MapInfo Tables
folder can have different coordinate systems, or the entire MapInfo
Tables folder can have a single coordinate system.

You can use a *.csf* file to define the coordinate system for your
MapInfo data. Use the **Define Coordinate System** executable that is
delivered with the software to create the *.csf* file.

When you are working with a MapInfo Tables folder that has multiple
tables, you can use the *.ini* file to specify the *.csf* files for the
tables that have different coordinate systems. You must name the *.ini*
file using the same name as the MapInfo Tables folder you specified when
you created the data server connection in the **Connection Wizard**.

When you are working with a seamless table that contains tables in
different coordinates systems, the *.ini* file should have the same name
as that of the MapInfo Tables folder.

The data server looks at the *\<MapInfo workspace name\>.ini* file to
determine the name of the *.csf* file that it is to use for each MapInfo
table.

If the *.ini* file is not found in the workspace folder specified in the
connection wizard, then the server checks for the existence of the
*.csf* file in the folder containing the base table.

**Syntax:**

The syntax for the **COORDINATE SYSTEM:** keyword for the case where you
have one coordinate system (and therefore one *.csf* file) for all
MapInfo tables is as follows:

COORDINATE SYSTEM:

\<MapInfo Tables Folder\> = \<full path and filename of *.csf* file\>

**Example:**

city=d:\\city\\city.csf

**Syntax:**

The syntax for the **COORDINATE SYSTEM:** keyword for the case where you
have a different coordinate system (and therefore a different *.csf*
file) for each MapInfo table is as follows:

COORDINATE SYSTEM:

\<MapInfoTable1\> = \<full path and filename of *.csf* file\>

\<MapInfoTable2\> = \<full path and filename of *.csf* file\>

**Example:**

roads=d:\\city\\roads.csf

rivers=d:\\city\\rivers.csf

**Syntax:**

The syntax for the case where you have seamless tables uses a
concatenation of the seamless table name followed by an under bar and
the base table name as the name of the coverage:

COORDINATE SYSTEM:

\<SeamlessTableName1_BaseTableName1\> = \<full path and filename of
*.csf* file\>

\<SeamlessTableName1_BaseTableName2\> = \<full path and filename of
*.csf* file\>

**Example:**

In the following example, it is assumed that you have a seamless table
named Table1, and its corresponding base tables are named base1 and
base2:

COORDINATE SYSTEM:

Table1_base1=d:\\coverage1\\base1.csf

Table1_base2=d:\\coverage1\\base2.csf

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you do not want to use a *.ini*
file, you can specify the coordinate system by placing one or more
*.csf* files in the directories containing your MapInfo data. Name the
*.csf* file using the name of the MapInfo table, with the *.csf*
extension. If you want to specify the same coordinate system for the
entire MapInfo Tables folder, place a .*csf* file with the same name as
your MapInfo Tables folder name in the folder containing your data.

When you are working with seamless tables, place the *.csf* file in the
folder containing the base table.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [MapInfo Data Server .INI                                             |
| File](the_mapinfo_data_server_ini_file.htm){target="_self"}           |
|                                                                       |
| [GEOMETRY TYPE (MapInfo)](geometry_type.htm){target="_self"}          |
|                                                                       |
| [TEXT](text.htm){target="_self"}                                      |
+-----------------------------------------------------------------------+
