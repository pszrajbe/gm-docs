### Creating Data Server .INI Files {#t132335 .heading3}

Your ArcView, MapInfo, CAD, I/CAD MAP, and File Geodatabase data may
require you to create a .ini file to perform certain tasks more
efficiently or to customize the way the software handles your data. The
*.ini* file allows you to specify additional parameters that the data
server may need in order to process your data. A *.ini* file is
necessary in most cases when you are using the ArcView, and MapInfo data
servers.

The *.ini* file is an ASCII file that you can create with a text editor,
such as Notepad.  You can also use the Define Warehouse Configuration
File utility (from the **Start** menu, navigate to **\<Product\> \>
Define Warehouse Configuration File**) to help you create a *.ini* file
and set *.ini* file variables (keywords). The Define Warehouse
Configuration File utility guides you through creating or validating a
*.ini* file.  This utility has self-documenting *.ini* variables to help
you determine which entries or keywords are needed in the *.ini* file.
 Follow the simple instructions on the dialog boxes for creating or
validating *.ini* files.

Unless you are only working with one project, you should place your
*.ini* files in each of your project directories. This is the best way
to ensure that the software uses the correct *.ini* file for each
project.

The software first looks for *.ini* files in the *\\Warehouses* folder.
If an *.ini* file is found in the *\\Warehouses* folder, it uses that
*.ini* file. If an *.ini* file is not found in the *Warehouses* folder,
it then looks in the project folder. It is recommended that you place
the *.ini* file in the project folder in order to avoid confusion about
which *.ini* file the software is using.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If a *.ini* file exists in both
the software\'s *\\Warehouses* folder and in the project folder, the one
in the project folder is ignored.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
Changes in INI text variable values are not honored when feature caching
is enabled for a warehouse connection.  They are honored when a feature
cache is first created, but if changes subsequently occur, the feature
cache must be refreshed.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Data Server .INI Files](132334.htm){target="_self"}                  |
|                                                                       |
| [ArcView Data Server .INI                                             |
| File](the_arcview_data_server_ini_file.htm){target="_self"}           |
|                                                                       |
| [CAD Data Server .INI                                                 |
| File](the_cad_data_server_ini_file.htm){target="_self"}               |
|                                                                       |
| [File Geodatabase Data Server .INI File -                             |
| Introduction](532019.htm){target="_self"}                             |
|                                                                       |
| [I/CAD MAP Data Server .INI                                           |
| File](the_i_cad_map_data_server_.ini_file.htm){target="_self"}        |
|                                                                       |
| [KML Data Server .INI File](137675.htm){target="_self"}               |
|                                                                       |
| [MapInfo Data Server .INI                                             |
| File](the_mapinfo_data_server_ini_file.htm){target="_self"}           |
|                                                                       |
| [WCS Data Server .INI File](264770.htm){target="_self"}               |
|                                                                       |
| [WMS Data Server .INI File](608630.htm){target="_self"}               |
|                                                                       |
| [WMTS Data Server .INI File](710634.htm){target="_self"}              |
+-----------------------------------------------------------------------+
