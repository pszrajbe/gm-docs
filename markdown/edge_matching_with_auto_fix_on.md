#### Edge Matching with Auto Fix On {#t341689 .heading4}

The following procedure shows you how to use Edge Match to detect
candidate features for edge matching, and how to automatically resolve
the matches.  The unresolved matches are output to a queue that you can
review with Queued Edit.

Edge Match requires you to specify four warehouse connections:  a
connection for each of the two features that are being edge matched
(which can both be the same connection), a connection where the edge
matching rules are located, and a connection where the output queue is
stored. Select **Toolbox \> Edge Match \> Automated**.

### Procedure {#procedure .heading3}

1.  On the **Edge Match** dialog box **Input** tab, select the
    connections where the features are found, and select the connection
    where the rules are found.

    ![](o342055.png){#f342055 .hgdalloutputslinkedgeomediatemplate
    height="329" width="578" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Click the **Rules** tab, and select the rule(s) to execute.

    ![](o342056.png){#f342056 .hgdalloutputslinkedgeomediatemplate
    height="329" width="578" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  If you want Edge Match to automatically attempt to fix all rules,
    click Auto fix all rules.

    OR

    If you want to specify particular rules for Edge Match to attempt to
    fix, do this:

    1.  Click the plus sign (+) beside the rule.

        ![](o342057.png){#f342057 .hgdalloutputslinkedgeomediatemplate
        height="66" width="215" vspace="0" hspace="0" align="bottom"
        border="0"}

        *The treeview expands to show the names of the defined rules.*

        ![](o342058.png){#f342058 .hgdalloutputslinkedgeomediatemplate
        height="69" width="231" vspace="0" hspace="0" align="bottom"
        border="0"}

    2.  Select the rule you want to execute.

        *The parameters display on the right.*

        ![](o342059.png){#f342059 .hgdalloutputslinkedgeomediatemplate
        height="241" width="554" vspace="0" hspace="0" align="bottom"
        border="0"}

    3.  Click the value in the **Auto fix** parameter **Value** cell,
        click the drop-down arrow, and select **Yes**.

        ![](o342065.png){#f342065 .hgdalloutputslinkedgeomediatemplate
        height="186" width="215" vspace="0" hspace="0" align="bottom"
        border="0"}

        OR

        Click the **Auto fix all rules** check box.

4.  Click the **Output** tab.

5.  Select a connection for the output queue, and enter a unique name
    for the queue.

6.  To include both matching and not matching results to the queue,
    check **Add unmatched results to queue**.

7.  To exclude coincident features (features with xy separation within
    the snap tolerance) from the output queue, check **Exclude
    coincident features**, which is enabled only when **Add unmatched
    results to queue** is checked.

8.  (Optional) Click **View statistics**.

    ![](o342066.png){#f342066 .hgdalloutputslinkedgeomediatemplate
    height="331" width="579" vspace="0" hspace="0" align="bottom"
    border="0"}

9.  Click **OK**.

    *If* **View statistics** *was selected, the edge match statistics
    display.*

    ![](o342067.png){#f342067 .hgdalloutputslinkedgeomediatemplate
    height="179" width="368" vspace="0" hspace="0" align="bottom"
    border="0"}

10. Click **Cancel** to close the statistics dialog box.

    *A [![](arrowright.gif){#i386656 .expandicon border="0"}static
    queue](javascript:toggleBlock('386656') "Clearing QE tables workflow"){#h386656
    .expandingblocktemplate target="_self"} is created and activated for
    you to review in Queued Edit.*

    ::: {#d386656 .expandingblock style="display:none"}
    All Static Queue table reference/metadata is stored in the
    **GQueue** table, as shown in the image below. The Static Queue
    table name entries are in the **Queue Name** column. If you remove
    or delete these static queues by manually editing the warehouse, the
    metadata in the GQueue table is not deleted. However, if you delete
    the static queue from the GeoMedia professional Queued Edit control,
    the metadata is created properly.

    ![QE Issue](o376960.png){#f376960
    .hgdalloutputslinkedgeomediatemplate height="167" width="473"
    vspace="0" hspace="0" align="bottom" border="0"}
    :::

    ![](o342068.png){#f342068 .hgdalloutputslinkedgeomediatemplate
    height="70" width="754" vspace="0" hspace="0" align="bottom"
    border="0"}

    *The* **Queued Edit Data Window** *opens, displaying the list of
    queue items that failed the detection tests and do not have
    matches.*

    ![](o342069.png){#f342069 .hgdalloutputslinkedgeomediatemplate
    height="183" width="856" vspace="0" hspace="0" align="bottom"
    border="0"}

    *The Queued Edit Map Window displays the original feature geometries
    in* **Recordset1Geometry** *and* **Recordset2Geometry***.  The
    endoints of the original features are displayed in*
    **EdgeMatchGeometry***.*

11. To see the resolved, adjusted feature geometries, add the feature
    classes to the Queued Edit legend (using **Home** \> **Legends \>
    Add Legend Entries**) for display in the **Queued Edit Map Window**.

    ![](o342070.png){#f342070 .hgdalloutputslinkedgeomediatemplate
    height="287" width="640" vspace="0" hspace="0" align="bottom"
    border="0"}

12. Use Queued Edit to navigate through the queue and examine the
    matches that are resolved and unresolved.
