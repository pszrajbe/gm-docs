### Using the Publish Address Geocoding Index Wizard {#t143893 .heading3}

The following workflow gives you an introduction to the ****Publish
Address Geocoding Index**** wizard.  First, you publish an AGI file by
using a warehouse connection, and then you modify the geocoding model
file, defining default column names for the wizard input fields.
 Finally, you create a geocoding directory that contains more than one
dataset.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
In using this wizard, it is extremely important that you carefully
verify all of the data on each page before clicking the ****Next****
button at the bottom right of the page to accept the data and advance to
the next page.

1.  Select **GeoMedia Desktop 2023 \> Publish Address Geocoding Index**
    from **Start** menu to display the **Publish Address Geocoding
    Index** wizard.

    ![](o143894.png){#f143894 .hgdalloutputslinkedgeomediatemplate
    height="361" width="467" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Type the appropriate filename and path in the ****Geocoding model
    filename**** field, or select it from the drop-down list or through
    clicking ****Browse****; then click ****Next****.

    ![](o143895.png){#f143895 .hgdalloutputslinkedgeomediatemplate
    height="361" width="467" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Click ****New Connection**** on the second wizard page to display
    the standard warehouse ****New Connection**** dialog; then, follow
    standard procedures to create the appropriate connection.

    *Once the connection is complete, you are returned to the wizard
    connection page.*  

4.  Select the appropriate feature class from the ****Feature class****
    drop-down list.

5.  Optionally, click ****Filter**** to define an attribute filter for
    the selected feature class on a ****SQL Filter**** dialog. The
    filter expression should be a valid WHERE clause in SQL, but without
    the "where", for example, 'ID not in (34,78,94)'.

6.  Select the appropriate ****Concurrent street attribute**** or
    ****\<None\>**** from the drop-down list.  

7.  ****Include streets that have no address ranges**** check box. The
    check box is visible only for the centerline geocoding models. If it
    is not checked then the street segments (records) with missing house
    numbers on both sides are not stored in the geocoding index file.
    This allows for the reduction of the index file size, construction
    time and improvements to geocoding performance. However, streets are
    often intersected by small segments having no range data. Ignoring
    them (leaving the checkbox un-checked) results in failure to geocode
    corresponding intersection addresses. Checking this option forces
    all street segments/records to be built into the AGI file, even if
    such street segments have missing address range data. In a rare case
    when all street segments have no range data, this street will be
    considered as a potential match. The default value is \'No\'
    (unchecked). If appropriate, check the ****Include streets that have
    no address ranges**** check box and click ****Next****.

    ![](o143896.png){#f143896 .hgdalloutputslinkedgeomediatemplate
    height="361" width="467" vspace="0" hspace="0" align="bottom"
    border="0"}  

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The ****Enable reverse
geocoding**** option only functions in the context of the GeoMedia
WebMap Location Utility Web Service.

1.  Select the appropriate ****Address definition**** from the drop-down
    list on the next page.

    ![](o143897.png){#f143897 .hgdalloutputslinkedgeomediatemplate
    height="361" width="467" vspace="0" hspace="0" align="bottom"
    border="0"}

    *The set of Address elements is updated to address elements that are
    required or useful in geocoding for this Address definition.*

2.  Select an attribute to be used for each of the required ****Address
    elements****, whose field names are in ****Bold**** font.

    You can also define the address elements that are not required but
    which can provide for a more exact match.  The non-required field
    names are in normal font.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Be sure to review
    your associations after you have defined each one to be certain the
    correct attribute is defined for each address element.

    ![](o143898.png){#f143898 .hgdalloutputslinkedgeomediatemplate
    height="542" width="478" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Verify the values; then click ****Next****.

4.  Specify the Left/Right From/To start and end address number
    attributes from the corresponding drop-down lists on the next page.

    ![](o143899.png){#f143899 .hgdalloutputslinkedgeomediatemplate
    height="361" width="467" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Verify the values; then click ****Next****.

6.  Read the text at the top of the Matching Index wizard page to better
    understand how this function works; then create or select a
    ****Matching Index**** to improve matching performance.  

7.  Accept the default ****Matching Index**** definition for this page
    by clicking ****Next****, select another predefined definition, or
    create a custom definition on this page, and then click
    ****Next****.

    ![](o143900.png){#f143900 .hgdalloutputslinkedgeomediatemplate
    height="361" width="467" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The index editing
    buttons to the left of ****Clear All**** are, from left to right,
    ****Add****, ****Properties****, ****Delete****, ****Move Up****,
    and ****Move Down****.   ****Add**** displays the ****Add To
    Matching Index**** dialog for adding a new substring to the matching
    index. 

8.  Specify the Address Geocoding Index file to be generated when the
    wizard is completed.  Accept the default name (which is the database
    name) for the AGI file, type a different name in the ****Address
    geocoding index filename**** field, or select another filename
    through ****Browse****. After accepting the default or changing the
    filename, click ****Next****.

    ![](o143901.png){#f143901 .hgdalloutputslinkedgeomediatemplate
    height="361" width="467" vspace="0" hspace="0" align="bottom"
    border="0"}

9.  Specify the optional geocoding directory file to be created or
    updated.   This file contains references to the dataset and AGI
    file.

10. Check the ****Add to geocoding directory**** check box to create the
    directory file.  Then, type or select the appropriate values for the
    ****Geocoding directory filename**** and ****Geocoding dataset
    name****, and optionally type a ****Geocoding dataset
    description****.

    ![](o143902.png){#f143902 .hgdalloutputslinkedgeomediatemplate
    height="361" width="467" vspace="0" hspace="0" align="bottom"
    border="0"}

11. Verify the values; then click ****Next**** to display a review page
    that lists all input.

     ![](o143903.png){#f143903 .hgdalloutputslinkedgeomediatemplate
    height="565" width="476" vspace="0" hspace="0" align="bottom"
    border="0"} 

12. Carefully verify all input information because it is very important
    that this information be correct.

13. After verifying the accuracy of all the information, click ****Save
    Profile****, type the appropriate profile name on the ****Save
    Profile To**** dialog box; then click Save to save the profile and
    to return to the wizard page.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The profile saves
    all your input information and lets you quickly recall all input.
     The next time the AGI must be built, this file can be loaded to
    populate the input information, and you can quickly update the AGI.
     This is useful after the source warehouse has been updated with new
    records, such as a new subdivision or when a city annexes new
    property.  You can also use the profile for command-line processing
    to build the AGI file.  

14. Click ****Finish**** to start generating the AGI file.

    ![](o143904.png){#f143904 .hgdalloutputslinkedgeomediatemplate
    height="431" width="467" vspace="0" hspace="0" align="bottom"
    border="0"}

During AGI file generation the process log is displayed, which lets you
see why specific records could not be added to the AGI (such as missing
required field values) and the number of records added to the AGI.

- Once the process is complete the final statistics are displayed for
  review, and you can save the process log by clicking ****Save Log
  File****.
- Click ****Close**** to exit the utility.
- To load an existing profile, you restart the ****Publish Address
  Geocoding Index**** utility.
- Click ****Load Profile**** on the first wizard page, select the
  appropriate profile, and then click ****Open**** to load the saved
  input information.  You are then ready to build the AGI and directory
  files again or to exit by clicking ****Cancel****.

+---------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                        |
|                                                                                 |
| [Overview of the Publish Address Geocoding Index File                           |
| Utility](overview_publish_address_geocoding_index_file.htm){target="_self"}     |
|                                                                                 |
| [Building an Address Geocoding Index                                            |
| File](building_an_address_geocoding_index_file.htm){target="_self"}             |
|                                                                                 |
| [Overview](overview_geocoding.htm){target="_self"}                              |
|                                                                                 |
| [Input](input.htm){target="_self"}                                              |
|                                                                                 |
| [Output](output.htm){target="_self"}                                            |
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
