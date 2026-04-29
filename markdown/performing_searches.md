#### Performing Searches {#t131792 .heading4}

The **Search** command lets you perform a search to locate a point of
interest in the map window and display the results in the data window.
You can type a text string to search the specified set of features for
attribute values that match this string.  Once the items are located
through the search, you can edit or perform any other task appropriate
for your particular workflow.

This command lets you perform two types of searches:

- *Ad hoc* searches, with the entered search string applied to all
  applicable attributes.
- *Predefined searches*, previously created through the **Searches**
  command with your control over the SQL used for the search, the
  identification of the attribute(s) to be searched, and the provision
  of caption(s) for each search operand.

You can perform both types of searches on any set of features chosen on
the **Search** dockable control.

1.  Select **Analysis \> Utilities \> Searches \> Search** (GeoMedia
    Professional) or **Analysis \> Utilities \> Search** (GeoMedia
    Advantage and GeoMedia Essentials) or **Home \> Locations \> Find
    Address \> Search** (GeoMedia Viewer) to open the
    **[Search](search_dockable_control.htm "Search Dockable Control"){#h131794
    .jumptemplate target="_self"}** dockable control.

2.  To perform an ad hoc search, select a set of features from the
    Search input drop-down list. Continue to Step 3.

    OR

    To perform a predefined search, select a predefined search from the
    **Searches** branch of the treeview in the **Search input**
    drop-down list.  Go to Step 4.

3.  Enter the appropriate text value for the attributes.  Go to step 5.

4.  For a predefined search requiring one or more attribute
    substitutions, type the attribute values for the attributes in the
    right column of the **Attribute values grid**.  The left column of
    the grid is populated by the parameter names extracted from the SQL
    of the predefined search.  (If the search does not require an
    attribute substitution, the grid will not be visible on the dockable
    control.)

5.  Click **Search** to perform the search and to display the results.

For an ad hoc search, if the attribute value entered is numeric, the
constructed query searches all Text and Memo fields for the entered
value and compares all numeric fields to see if they are equal to the
entered value.  If the attribute value entered is not numeric, the
constructed query searches all Text and Memo fields for the entered
value.  For the non-numeric comparisons, the constructed string uses the
*like* operator and assumes that you have entered the appropriate
wildcard characters if necessary.

For a predefined search, the command substitutes the values entered for
the SQL parameters, executes the query, and feeds the results into the
**Queued Edit** system.  You can scroll through the results using the
**Queued Edit** fields and options that are presented on the **Search**
dockable control.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Searching for Features](131789.htm){target="_self"}                  |
|                                                                       |
| [Creating and Modifying                                               |
| Searches](creating_and_modifying_searches.htm){target="_self"}        |
+-----------------------------------------------------------------------+
