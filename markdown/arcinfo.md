### Workflow for ArcView and MapInfo Data Servers {#t121617 .heading3}

Define a Warehouse Configuration File for ArcView and MapInfo Data
Servers (optional)

1\. Select **GeoMedia Desktop 2023 \> Define Warehouse Configuration
File** from **Start** menu to define the warehouse configuration file.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}For GeoMedia Viewer, select
**GeoMedia Viewer 2023 \> Define Warehouse Configuration File** from
**Start** menu**.**

2\. Select the data server from the list for which you want to define
the warehouse configuration file.

3\. ArcView and MapInfo Data Servers require you to specify the
following warehouse information:

**Workspace folder** - Browse or enter the name of the respective Data
Server workspace folder.

**Coordinate system file** - Browse or enter the name of the coordinate
systems file (.csf). If needed, create a new CSF file.

4\. Select an existing warehouse configuration file to be edited, or
enter a new name for the warehouse configuration file to be created.

5\. Click **Next** to open the panel to set values for INI keywords.

6\. In the **Available keywords** list, select an INI keyword to see its
description.

7\. If you want to modify the value of an INI keyword, select it in the
**Available keywords** list and click **Add**.

The [Modify Keyword Value
dialog](modify_keyword_value_dialog_box.htm "Modify Keyword Value Dialog"){#h121621
.jumptemplate target="_self"} opens.

8\. In the Modify Keyword Value dialog, modify the **Value** of the
syntax and click **OK** to return to the wizard.

9\. If needed, to remove keywords, select a keyword from the **Selected
keywords** list and click **Remove**.

10\. Click **Finish** to save the INI file.

Define a Code Page File for ArcView Data Server

A Code Page file (CPG) is part of the shapefile specification that is
used to define the text encoding to be used by the Data Server. To
ensure that a CPG file is used, its name must match that of the SHP file
in the same folder. If no CPG file exists, the text encoding is
determined by the INI file, and if no INI file is provided or the text
encoding is not specified within the INI file, then it defaults to ANSI
encoding.

When exporting a SHP file a CPG is not produced since the proper text
encoding is embedded in the DBF file.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define Warehouse Configuration File                  |
| Utility](121614.htm){target="_self"}                                  |
|                                                                       |
| [Introduction to Define Warehouse Configuration                       |
| File](introduction_define_warehouse_config_files.htm){target="_self"} |
|                                                                       |
| [Workflow for CAD Data Servers](cad_data_servers.htm){target="_self"} |
|                                                                       |
| [Workflow for File Geodatabase Data                                   |
| Server](532312.htm){target="_self"}                                   |
|                                                                       |
| [Workflow for G/Technology Data Server](326004.htm){target="_self"}   |
|                                                                       |
| [Workflow for I/CAD Map Data Server](326021.htm){target="_self"}      |
|                                                                       |
| [Workflow for KML Data Server](326024.htm){target="_self"}            |
|                                                                       |
| [Workflow for WCS Data Server](326031.htm){target="_self"}            |
|                                                                       |
| [Workflow for WMS Data Server](326059.htm){target="_self"}            |
|                                                                       |
| [Workflow for WMTS Data Server](710504.htm){target="_self"}           |
|                                                                       |
| [First Panel - Select Data Server                                     |
| Dialog](select_data_server_dialog_box.htm){target="_self"}            |
|                                                                       |
| [Second Panel - Set Values for INI                                    |
| Keywords](set_values_for_ini_keywords_dialog_box.htm){target="_self"} |
|                                                                       |
| [Modify Keyword Value                                                 |
| Dialog](modify_keyword_value_dialog_box.htm){target="_self"}          |
|                                                                       |
| [Geometry Type - MapInfo Server Keyword Value                         |
| Dialog](geometry_type_mapinfo_dialog_box.htm){target="_self"}         |
|                                                                       |
| [Font-related keywords                                                |
| Dialog](font-related_keywords_dialog_box.htm){target="_self"}         |
|                                                                       |
| [Technical Support and                                                |
| Information](customer_support_1.htm){target="_self"}                  |
|                                                                       |
| [About Hexagon](573725_9.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_8.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
