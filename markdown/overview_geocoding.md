### Overview {#t143890 .heading3}

The **Publish Address Geocoding Index** utility builds a geocoding index
based on a user-specified geocoding model file (.*xml*).  Several
predefined geocoding models are delivered with the utility, and you can
create more models as necessary.

The geocoding model contains the following components:

Base address definition---An address format used to store the reference
data in the index file.  During the publishing, all reference addresses
are transformed to this format, standardized, and stored in the AGI
file.  During geocoding, all addresses are also transformed to this
format and then matched field-by-field to the addresses from the
geocoding index.

Preprocessing options---Rules applied for all input strings during both
index building and geocoding before the transformation.  These options
are required to simplify the transformation rules.  They can include,
for example, uppercasing the input string, converting blank Unicode
characters to ASCII space, and so forth.

Index configuration---Contains the following information related to the
construction of the AGI file:

- One or more *matching index(es)*.  The matching index defines which
  addresses should be considered as *similar* and how they should be
  ordered internally within the index.
- The suggested names of the most probable reference data tables
  (feature classes) along with the suggested field names for different
  address elements.
- Range address element declaration and the suggested field names for
  range elements in reference data (only for centerline geocoding
  models, as described later).
- Transformation rules for reference data to the base address format.

Geocoding configuration---Contains transformation rules used in the
geocoding engine for addresses to be geocoded.  This is not used in the
index publishing process.

The format of the geocoding model file is described in the delivered
*gmagcmod.xsd* file.  

You can perform the geocoding on both point and linear reference data.
 Therefore, there are the following two types of the geocoding models:

Rooftop geocoding model---The reference data consists of any geometries
with address descriptions.  For any geometry, its centroid, or center
point, is stored in the AGI file.  The result of the geocoding is the
one of these centroids that most closely matches the address
description.

Centerline geocoding model---The reference data consists of set of
street centerlines with address descriptions.  Every centerline has
house numbers as a special address element ('Range' address
element). These are either 'from' and 'to' house numbers or 'from left',
'from right', 'to left', and 'to right' house numbers.  The result of
the geocoding is obtained by interpolating the house number along the
street centerline.

+---------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                        |
|                                                                                 |
| [Overview of the Publish Address Geocoding Index File                           |
| Utility](overview_publish_address_geocoding_index_file.htm){target="_self"}     |
|                                                                                 |
| [Building an Address Geocoding Index                                            |
| File](building_an_address_geocoding_index_file.htm){target="_self"}             |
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
