### Geocoding Multiple Addresses {#t131922 .heading3}

The **Geocode Addresses** command lets you perform address geocoding of
an entire feature class, query, categorized feature, or reference
feature and then output the geocoding results as a new query of the
geocoded points.  You can display these resultant points in a map window
and/or the nongraphic attributes of the geocoded points in a data
window.  For map window optimum display results, you can define the
output minimum match score, offset distance and unit, and the style of
the point geometry using the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** and **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog boxes.

1.  Select **Analysis \> Geocoding \> Geocode Addresses** to open the
    **[Geocode
    Addresses](geocode_addresses_dialog_box.htm "Geocode Addresses Dialog Box"){#h131923
    .jumptemplate target="_self"}** dialog box.
2.  Select a table from the **Geocode addresses in** drop-down list.
3.  Enter a **Geocoding directory file** or use **Browse** to make your
    selection.
4.  Select data set from the **Geocoding dataset** drop-down list.
5.  Select the address format from the **Input address format**
    drop-down list.
6.  For **Address attributes**, ensure that the **Address element**
    names match the correct field (**Attribute name**) names from the
    input data.
7.  *Optional:*  Click **Attributes** to open the **[Output
    Attributes](output_attributes_dialog_box.htm "Output Attributes Dialog Box"){#h131073
    .jumptemplate target="_self"}** dialog box and to change query
    properties; that is, change some or all of the attributes of the
    query results.
8.  *Optional:*  Click **Advanced** to open the **[Advanced
    Properties](advanced_properties_dialog_box.htm "Advanced Properties Dialog Box"){#h131926
    .jumptemplate target="_self"}** dialog box to set the **Minimum
    match score** and an **Offset distance** and corresponding unit.
9.  *Optional:*  Change the **Query name** and/or **Description** on the
    **Geocode Addresses** dialog box.
10. To see the results in a map window, check the **Display geocoded
    points in map window** check box; then select the appropriate **Map
    window name**.
11. *Optional:*  Click **Style** to define the display settings for the
    results in the map window.
12. To see the results in a data window, check the **Display geocoded
    points in data window** check box; then select the appropriate
    **Data window name**.
13. When you have defined the appropriate settings, click **OK** to see
    the results.

###  {#section .heading3}

Geocoding Addresses with Multiple Data sets

1.  With a GeoWorkspace open, connect to two warehouses.
2.  Select **Analysis \> Geocoding \> Geocode Addresses** to open the
    **[Geocode
    Addresses](geocode_addresses_dialog_box.htm "Geocode Addresses Dialog Box"){#h131923_2
    .jumptemplate target="_self"}** dialog box.
3.  Select a table from the **Geocode addresses in** drop-down list.
4.  Enter a **Geocoding directory file** or use **Browse** to make your
    selection.
5.  From the **Geocoding dataset** drop-down list, select **\<By address
    element\>.**
6.  Select an element name from another warehouse from the **Address
    element name** drop-down list.
7.  From the **Input address format** drop-down list, select the format.
8.  In the **Address attributes** grid, note that the address elements
    have a field mapped automatically for the attribute.  This was
    defined through the Geocoding Model file used to build the Address
    Geocoding Index file (.AGI).
9.  Tab out of the grid to enable the remainder of the **Geocode
    Addresses** data.
10. Verify that the check boxes to display the output to the map window
    and to the data window are checked and that the map window display
    style is appropriate.
11. Click **OK** to see the results.
12. Inspect the results, and note that there are extra attributes added
    by the **Geocode Addresses** query.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}The results are a query, and thus
this query can be edited in the usual manner.  It can also be placed in
part of a series of queries, as well as being persisted with the
GeoWorkspace.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Geocoding](131915.htm){target="_self"}                               |
|                                                                       |
| [Finding an Address](finding_an_address.htm){target="_self"}          |
|                                                                       |
| [Intersection Geocoding](intersection_geocoding.htm){target="_self"}  |
+-----------------------------------------------------------------------+
