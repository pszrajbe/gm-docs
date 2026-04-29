#### Edge Matching with Auto Fix Off {#t341688 .heading4}

The following procedure shows you how to use Edge Match to detect
candidate features for edge matching.  The candidate features are output
to a queue that you can review with Queued Edit.  You can then use
Interactive Edge Match to resolve the matches.

Edge Match requires you to specify four warehouse connections:  a
connection for each of the two features that are being edge matched
(which can both be the same connection), a connection where the edge
matching rules are located, and a connection where the output queue is
stored.

### Procedure {#procedure .heading3}

1.  Select **Toolbox \> Edge Match \> Automated**.

2.  On the **Edge Match** dialog box **Input** tab, select the
    connections where the features are found, and select the connection
    where the rules are found.

    ![](o342055.png){#f342055 .hgdalloutputslinkedgeomediatemplate
    height="329" width="578" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Click the **Rules** tab, and select the rule(s) to execute.

    ![](o342056.png){#f342056 .hgdalloutputslinkedgeomediatemplate
    height="329" width="578" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Click the plus sign (+) beside the rule.

    ![](o342057.png){#f342057 .hgdalloutputslinkedgeomediatemplate
    height="66" width="215" vspace="0" hspace="0" align="bottom"
    border="0"}

    *The treeview expands to show the names of the defined rules.*

    ![](o342058.png){#f342058 .hgdalloutputslinkedgeomediatemplate
    height="69" width="231" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  If you want to see the parameters for a rule, select the rule name.

    *The parameters display on the right.*

    Note that **Auto fix** is set to **No** for this procedure.

    ![](o342059.png){#f342059 .hgdalloutputslinkedgeomediatemplate
    height="241" width="554" vspace="0" hspace="0" align="bottom"
    border="0"}

6.  Click the **Output** tab, select a warehouse where you want to store
    the output queue, and enter a unique name for the queue.

7.  To include both matching and not matching results to the queue,
    check **Add unmatched results to queue**.

8.  To exclude coincident features (features with xy separation within
    the snap tolerance) from the output queue, check **Exclude
    coincident features**, which is enabled only when **Add unmatched
    results to queue** is checked.

9.  If you want to display a dialog box showing statistics about the
    edge match process, click **View statistics**.

    ![](o342060.png){#f342060 .hgdalloutputslinkedgeomediatemplate
    height="331" width="580" vspace="0" hspace="0" align="bottom"
    border="0"}

10. Click **OK**.

    *Edge Match runs, and, if you clicked* **View statistics***, a
    statistics dialog box is displayed.*

    ![](o342061.png){#f342061 .hgdalloutputslinkedgeomediatemplate
    height="179" width="368" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you want to
    display the statistics in a text editor, click **Report**.

11. Click **Cancel** to close the statistics dialog box.

    *A [![](arrowright.gif){#i386656 .expandicon border="0"}static
    queue](javascript:toggleBlock('386656') "Clearing QE tables workflow"){#h386656
    .expandingblocktemplate target="_self"} of features that failed the
    detection test is created and activated for you to review in Queued
    Edit.*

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

    ![](o342062.png){#f342062 .hgdalloutputslinkedgeomediatemplate
    height="70" width="754" vspace="0" hspace="0" align="bottom"
    border="0"}

    *If you have set the* **Queued Edit Data Window** *option in Queued
    Edit, the* **Queued Edit Data Window** *opens, displaying the list
    of queue items (including the feature classes) that failed the
    detection tests and do not have matches.*

    ![](o342063.png){#f342063 .hgdalloutputslinkedgeomediatemplate
    height="240" width="805" vspace="0" hspace="0" align="bottom"
    border="0"}

12. Navigate through the queue and review each of the candidate matches.
     If the detection parameters have produced acceptable results for
    most of the features, continue to the next step.  If the results are
    not acceptable, close the queue, adjust the parameter values, and
    re-execute Edge Match.

13. If the candidate feature matches are acceptable, close the queue and
    re-execute with **Auto fix** enabled, or proceed through the queue,
    using [Interactive Edge
    Match](interactive_edge_match.htm "Interactive Edge Match"){#h342064
    .jumptemplate target="_self"} to adjust the matches that meet the
    detection criteria.
