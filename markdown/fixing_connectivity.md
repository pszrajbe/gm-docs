###### Fix Connectivity {#t131681 .heading6}

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
This topic applies to GeoMedia Advantage and Professional Tiers.

Use **Toolbox \> Validate Connectivity \> Fix Connectivity** in
conjunction with **[Query
Connectivity](validating_connectivity.htm "Query Connectivity"){#h131682
.jumptemplate target="_self"}** to automatically correct connectivity
problems within and between feature classes. The following problems may
be fixed with this command:

- Overshoots may be trimmed
- Undershoots may be extended
- Crossing lines may be broken
- Vertices may be inserted into crossing lines

Before running **Fix Connectivity**, you must first identify
connectivity problems using the **Query Connectivity** command. This
command generates an error query which can then be used as input to
**Fix Connectivity**. **Fix Connectivity** corrects as many problems as
possible and leaves residual problems for manual fixing.

1.  Run **Toolbox \> Validate Connectivity \> Query Connectivity** to
    determine the types of problems associated with your data.

2.  Select **Toolbox \> Validate Connectivity \> Fix Connectivity**.

3.  On the **[Fix
    Connectivity](fix_connectivity_dialog_box.htm "Fix Connectivity Dialog Box"){#h131683
    .jumptemplate target="_self"}** dialog box, select a query from the
    **Fix connectivity errors** list of anomalies.

4.  Select any or all of the **Connectivity errors to fix** check boxes.

5.  Click **OK**.

    The message **Fixing** \<query name\> and a progress bar are
    displayed as the connectivity problems are automatically fixed. A
    message is displayed when processing is complete giving statistics
    on the number of problems fixed per selected option.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Depending on the types of problems, it is recommended that you fix
  only one type of connectivity error at a time.
- You can use **[Edit
  Query](editing_a_query.htm "Editing a Query"){#h131685 .jumptemplate
  target="_self"}** to change parameters and/or tolerances for the
  **Query Connectivity** output query before running **Fix
  Connectivity**.
- You may stop processing at any point by pressing ESC; however, this
  does not undo any fixes that have already been made.
- In general, you should trim overshoots first, then fix undershoots,
  and, finally, break crossing lines or insert vertices into crossing
  lines.
- **Fix Connectivity** does not use coincidence, so, for example,
  inserting a break will not break coincident features.

If a target feature class contains required values that cannot be
automatically calculated, the
**[Properties](attributes_tab00000174.htm "Attributes Tab (Properties Dialog Box)"){#h131133
.jumptemplate target="_self"}** dialog box will appear for all features
to be converted.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Basic Connectivity](762830.htm){target="_self"}                      |
|                                                                       |
| [Query Connectivity](validating_connectivity.htm){target="_self"}     |
+-----------------------------------------------------------------------+
