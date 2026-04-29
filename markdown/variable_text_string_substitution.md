### Variable Text String Substitution {#t121202 .heading3}

The following types of text string variables are supported in the Batch
Plotting environment:

- Static variables (system variables and GeoWorkspace variables)
- User-defined variables (warehouse variables)

System variables include date and time. GeoWorkspace variables include
information about the map being placed, such as scale and projection
parameters.

User-defined warehouse variables include information associated with the
plot shape feature class (through attributes) used to place the Base
map.

Variable text strings are placed in the Layout template as standard
fields by using a unique syntax to identify it as a variable text
string. There is no distinction made between uppercase and lowercase.
Variable text strings within fields are supported when embedded within a
sentence, as well as when appearing stand-alone as "words". When the
layout sheet is composed, the text boxes in the layout sheet will be
evaluated. When a variable text string is encountered, the variable will
be replaced with the appropriate information obtained from the system,
from the Base map plot shape feature class (warehouse), or from the
GeoWorkspace. All original text symbology and formatting will be
maintained. Variable text strings are only supported when placed on the
Working Sheet in the Layout template.

Variables are identified in the Layout sheet through the use of an open
bracket ' \[ ' as the prefix and a closed bracket ' \] ' as the suffix
to the variable. When the \[\<variable\>\] text string is encountered,
\[\<variable\>\] will be substituted with the appropriate value.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Variable text string substitution
is only supported in the sheet composition workflow.

Supported Variables

  ------------------------------------------- -------------------------------------- -------------------------- ---------------------------------------------------------------------------------------------------------
  Type                                        Item                                   Variable                   Comments
  System                                      GM-Date                                \[GM-Date\]                Use regional settings for Short Date for formatting
  System                                      GM-Time                                \[GM-Time\]                Use regional settings for Short Date for formatting.
  GeoWorkspace (Layout Window Map Graphics)   GM-Scale                               \[GM-Scale\]               Scale value used is ALWAYS the plot scale used for the base Map.
  GeoWorkspace                                GM- Projection                         \[GM- Projection\]          
  GeoWorkspace                                GM-Datum                               \[GM-Datum\]                
  GeoWorkspace                                GM-Ellipsoid                           \[GM-Ellipsoid\]            
  GeoWorkspace                                GM- Longitude of Origin                \[GM- LongOrigin\]          
  GeoWorkspace                                GM-Latitude of Origin                  \[GM- LatOrigin\]           
  GeoWorkspace                                GM-Standard Parallel                   \[GM- StdParallel\]        Used when only one parallel is defined in projection.
  GeoWorkspace                                GM-Standard Parallel 1                 \[GM- StdParallel# 1\]     Used when two parallels are defined in projection.
  GeoWorkspace                                GM_Standard Parallel 2                 \[GM_StdParallel#2\]       Used when two parallels are defined in projection.
  GeoWorkspace                                GM-False East                          \[GM-False East\]           
  GeoWorkspace                                GM-False North                         \[GM- FalseNorth\]          
  GeoWorkspace                                GM-Zone Number                         \[GM- ZoneNumber\]          
  GeoWorkspace                                GM-Zone Name                           \[GM- ZoneName**\]**        
  GeoWorkspace                                GM-Azimuth Angle                       \[GM- AzimAngle\]           
  GeoWorkspace                                GM-Scale Reduction Factor              \[GM-SRF\]                  
  GeoWorkspace                                GM-Latitude of True Scale              \[GM-LTS\]                  
  GeoWorkspace                                GM- Hemisphere                         \[GM- Hemisphere\]          
  GeoWorkspace                                GM- GeoWorkspacePath                   \[GM- GeoWorkspacePath\]   Use UNC version of path if a shared network drive is reference.
  GeoWorkspace                                GM- GeoWorkspaceName                   \[GM- GeoWorkspaceName\]   Use UNC version of path if a shared network drive is reference.
  User-Defined                                Item                                   Variable                   Comments
  Plot shape feature class instance           Attribute Name (assorted attributes)   \[Attribute Name\]         Where \<Attribute Name\> is the attribute name / attribute alias name for the plot shape feature class.
  ------------------------------------------- -------------------------------------- -------------------------- ---------------------------------------------------------------------------------------------------------

+---------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                              |
|                                                                                       |
| [Overview of the Batch Plotting                                                       |
| Utility](overview_of_batch_plotting.htm){target="_self"}                              |
|                                                                                       |
| [Technical Summary](technical_summary.htm){target="_self"}                            |
|                                                                                       |
| [Attribute SmartFrame Groups in Layout                                                |
| Templates](attributing_smartframe_groups_in_layout_templates.htm){target="_self"}     |
|                                                                                       |
| [Create a New Select Batch Plotting                                                   |
| File](create_a_new_select_batch_plotting_file.htm){target="_self"}                    |
|                                                                                       |
| [Create a New Compose Batch Plotting                                                  |
| File](create_a_new_compose_batch_plotting_file.htm){target="_self"}                   |
|                                                                                       |
| [Create New Layout Sheets that Follow a Linear                                        |
| Network](creating_new_layout_sheets_that_follow_a_linear_network.htm){target="_self"} |
|                                                                                       |
| [Load an Existing Batch Plotting                                                      |
| File](load_an_existing_batch_plotting_file.htm){target="_self"}                       |
|                                                                                       |
| [Modify an Existing Batch Plotting                                                    |
| File](modify_an_existing_batch_plotting_file.htm){target="_self"}                     |
|                                                                                       |
| [Export Batch Plotting Files to Disk                                                  |
| Files](export_batch_plotting_files_to_disk_files.htm){target="_self"}                 |
|                                                                                       |
| [Print a Batch Plotting File](print_a_batch_plotting_file.htm){target="_self"}        |
|                                                                                       |
| [Command Line User Interface](command_line_user_interface.htm){target="_self"}        |
|                                                                                       |
| [GeoMedia Batch Plotting (.gbp) File Format - XML                                     |
| Schema](geomedia_batch_plotting_(.gbp)_file_format_-_xml_schema.htm){target="_self"}  |
|                                                                                       |
| [Sheet Selection Dialog Box](sheet_selection_dialog_box.htm){target="_self"}          |
|                                                                                       |
| [Sheet Composition Dialog Box](sheet_composition_dialog_box.htm){target="_self"}      |
|                                                                                       |
| [Sheet Composition Dialog Box - General                                               |
| Tab](sheet_composition_dialog_box_-_general_tab.htm){target="_self"}                  |
|                                                                                       |
| [Sheet Composition Dialog - Base Map                                                  |
| Tab](sheet_composition_dialog_box_-_base_map_tab.htm){target="_self"}                 |
|                                                                                       |
| [Sheet Composition Dialog Box - Overview Map                                          |
| Tab](sheet_composition_dialog_box_-_overview_map_tab.htm){target="_self"}             |
|                                                                                       |
| [Sheet Composition Dialog Box - Locator Index Map                                     |
| Tab](sheet_composition_dialog_box_-_locator_index_map_tab.htm){target="_self"}        |
|                                                                                       |
| [Sheet Composition Dialog Box - Adjoining Index Map                                   |
| Tab](sheet_composition_dialog_box_-_adjoining_index_map_tab.htm){target="_self"}      |
|                                                                                       |
| [Group Properties Dialog Box](group_properties_dialog_box.htm){target="_self"}        |
|                                                                                       |
| [Print Dialog Box](print_dialog_box.htm){target="_self"}                              |
|                                                                                       |
| [Settings Dialog Box](settings_dialog_box_batchplotting.htm){target="_self"}          |
|                                                                                       |
| [Export Options Dialog                                                                |
| Box](export_options_dialog_box_batchplotting.htm){target="_self"}                     |
|                                                                                       |
| [Export Browse for Folder Dialog                                                      |
| Box](export_browse_for_folder_dialog_box.htm){target="_self"}                         |
|                                                                                       |
| [Supporting Topics](121275.htm){target="_self"}                                       |
|                                                                                       |
| [About Hexagon](573725.htm){target="_self"}                                           |
|                                                                                       |
| [Product Documentation Copyright and Terms of Use](759985.htm){target="_self"}        |
+---------------------------------------------------------------------------------------+
