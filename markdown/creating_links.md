##### Creating Conflation Links {#t341707 .heading5}

To run **Create Conflation Links**, select connections for the input,
rules, and output; and select feature class matches to use for linking.
You can optionally enter a **Link set name,** which is a name that
describes one run of **Create Conflation Links**. As **Create Conflation
Links** runs, it creates the link set and assigns a date/time stamp to
the link set, and the link set name, if defined.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom"
border="0"} If you plan to share the Rules database, the users sharing
the database must all name the Rules connection in their GeoWorkspaces
using the same connection name.

Procedure

1.  Select **Toolbox \> Conflation \> Create Links**.

2.  (Optional) On the **Create Conflation Links** dialog, type a name
    for the set of links.

    ![](o342124.png){#f342124 .hgdalloutputslinkedgeomediatemplate
    height="349" width="391" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  In the **Connection 1** and **Connection 2** fields, select the
    connections that contain the features to link. Your selections are
    saved as user preferences.

4.  In the **Rules connection** field, select the connection containing
    the rules to use to create the links. Your selection is saved as a
    user preference.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you created
    conflation rules with a non-integer (not a short, integer, or Long
    data type) primary key from **Connection 1** or **Connection 2** on
    the **Feature Class Match** dialog before GeoMedia Fusion version
    6.1.2, the rules are no longer valid. The **Manage Conflation
    Rules** and **the Create Conflation Links** dialogs will not display
    that rule.

5.  In the **Output links connection** field, select the connection for
    the links to be stored. Your selection is saved as a user
    preference.

6.  Select the **Feature Classes** tab.

7.  Select the feature class matches to use for linking. You can click
    the individual matches or use the **Select All** and **Unselect
    All** buttons.

    ![](o342125.png){#f342125 .hgdalloutputslinkedgeomediatemplate
    height="349" width="391" vspace="0" hspace="0" align="bottom"
    border="0"}

8.  Click the **Options** tab.

9.  If you want to create link zones around the linked output in the map
    window, select **Output link zones**. A *Link zone* is an area
    around the linked features defined by distance parameters set on the
    **Geometry rules** tab of the **Manage Conflation Rules** dialog.
    Link zones display in the map window as areas around linked
    features. They display only if you select the **Output link zones**
    option in **Create Conflation Links**, and later select the [Display
    link zones](create_link_queues.htm "Creating Link Queues"){#h342193
    .jumptemplate target="_self"} option in **Create Link Queues**. The
    link zones are added to the Queued Edit Map Window legend.

10. To display the results of the linking process after the process
    completes, select **View link statistics**.

11. The option **Include all features** allows the **Create Conflation
    Links** command to automatically create links for all features. When
    selected, the command automatically increases the buffer distance as
    specified, and decreases the certainty value for each subsequent
    iteration. The command automatically stops once all the features
    have been linked or when the specified number of iterations has
    completed. The Create Conflation Links command therefore
    progressively links and includes all the features. Determining the
    appropriate parameters for **Increase buffer distance value by**,
    **Decrease certainty percentage by**, and **Maximum number of
    iterations** may require a few sample runs.\
    \
    ![CCL_Options3](createlinks3.png){#f748564
    .hgdalloutputslinkedgeomediatemplate height="358" width="397"
    vspace="0" hspace="0" align="bottom" border="0"}

12. Click **OK**.

    If you selected the **View link** **statistics** option, the
    **Create Conflation Links Statistics** dialog opens and lists the
    number of features processed and the number of resulting links for
    each class name.
