###### Query Connectivity {#t131677 .heading6}

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
This topic applies to GeoMedia Advantage and Professional Tiers.

Use **Toolbox \> Validate Connectivity \> Query Connectivity** to find
conditions caused by inaccurate digitizing, such as undershoots and
overshoots. These conditions are not necessarily errors, but they should
be examined to see if they need to be corrected to ensure that your data
is clean. This tool is designed for cleaning data that is collected in
the software, but it can be useful for data that has been imported.
**Query Connectivity** takes one or two feature classes or queries as
input and creates a new query containing the resulting anomalies as
output, based on the validating conditions that you select.

1.  Select **Toolbox \> Validate Connectivity \> Query Connectivity**.
2.  On the **[Query
    Connectivity](validate_connectivity_dialog_box.htm "Query Connectivity Dialog Box"){#h131678
    .jumptemplate target="_self"}** dialog box, select the feature class
    or query from the left **Features in** field.
3.  Select a feature class or query from the right **Features in**
    field.
4.  Click the appropriate **Find** check box for each condition to be
    found.
5.  Type the appropriate tolerance value and units in the **Tolerance**
    field.
6.  Verify the default name for the output query, or enter a new name in
    the **Query name** field.
7.  Enter a description for the output query. (Optional)
8.  Verify the default option to display the results in a map window, or
    click the **Display results in map window** option to remove the
    checkmark and to not display the results in the map window.
9.  If you are displa*yin*g the results in a map window, accept the
    default name or enter a new map window name.
10. Click **Style** to override the default display style for the
    validation results using the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box; then click **OK**.
11. Verify the default option to display the textual results in a data
    window, or click the **Display results in data window** option to
    remove the checkmark and to *not* display the results in the data
    window.
12. If you are displaying the results in a data window, accept the
    default name or enter a new data window name.
13. Click **OK** to validate connectivity.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- When running **Query Connectivity**, it is recommended that the
  GeoWorkspace coordinate system and the feature class coordinate system
  be the same.
- To validate connectivity within a single feature class or query, enter
  the same name in both the left and right **Features in** field.
- Once your validation results are displayed in a data window, you can
  fix certain anomalies with **[Fix
  Connectivity](fixing_connectivity.htm "Fix Connectivity"){#h131680
  .jumptemplate target="_self"}** and see the results in the map and
  data window dynamically. To do so, use **Map Window Properties** to
  center items in the select set. Turn off the locatability of anomalies
  using the **Legend right mouse** menu. When you select anomalies in
  the data window, the anomalies center and highlight in the map window.
- With *dynamic queued editing*, as you fix any problems, the anomalies
  are removed automatically from the map window and data window.
- After creating a query with **Query Connectivity**, you can use
  **[Edit Query](editing_a_query.htm "Editing a Query"){#h131685
  .jumptemplate target="_self"}** to change the validation conditions.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Basic Connectivity](762830.htm){target="_self"}                      |
|                                                                       |
| [Fix Connectivity](fixing_connectivity.htm){target="_self"}           |
+-----------------------------------------------------------------------+
