### Building an Address Geocoding Index File {#t143889 .heading3}

Address geocoding is the task of finding a geographical location given
an address string.  To perform this task, a potentially very large set
of reference data relating addresses and spatial geometry is used.
 Preprocessing this reference data can significantly accelerate the
search.  The preprocessed index structure is stored in the *Address
Geocoding Index* (AGI) file (.*agi)*, which is an Intergraph proprietary
binary format containing a complete geocoding index.

The ****Publish Address Geocoding Index**** utility provides a wizard to
publish the AGI files and to create an *Address Geocoding Profile* file
(.*agp*).  You can perform the publishing process interactively through
the wizard, or through a command-line interface to publish the index in
a batch operation, which takes the AGP file as input.  You access this
utility from ****Start \> GeoMedia Desktop 2023****. The publish command
also creates a directory file, which is used by the address geocoding
commands to reference one or more AGI files.

+---------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                        |
|                                                                                 |
| [Overview of the Publish Address Geocoding Index File                           |
| Utility](overview_publish_address_geocoding_index_file.htm){target="_self"}     |
|                                                                                 |
| [Overview](overview_geocoding.htm){target="_self"}                              |
|                                                                                 |
| [Input](input.htm){target="_self"}                                              |
|                                                                                 |
| [Output](output.htm){target="_self"}                                            |
|                                                                                 |
| [Using the Publish Address Geocoding Index                                      |
| Wizard](using_the_publish_address_geocoding_index_wizard.htm){target="_self"}   |
|                                                                                 |
| [Creating a Geocoding Directory with Two                                        |
| Datasets](creating_a_geocoding_directory_with_two_datasets.htm){target="_self"} |
|                                                                                 |
| [Command-line Parameters](436573.htm){target="_self"}                           |
|                                                                                 |
| [About Hexagon](573725_11.htm){target="_self"}                                  |
|                                                                                 |
| [Product Documentation Copyright and Terms of                                   |
| Use](759985_10.htm){target="_self"}                                             |
+---------------------------------------------------------------------------------+
