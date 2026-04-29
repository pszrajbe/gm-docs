#### Conflate Data {#t341716 .heading4}

**Conflate Data** conflates one or two data sets into a single conflated
output data set by acting upon the links created and edited by Create
Conflation Link Queues and Add Conflation Links.  This command also uses
conflation rules created in Manage Conflation Rules.  The conflated
features are output to a GeoMedia read-write warehouse or to queries
(one per feature class).

When the command starts, it checks to see if any conflation queues exist
in the Queued Edit query folder.  If queues exist, each linked queue is
checked to see if any items in the queue are marked for deletion.  These
items are removed from the queue.  If the feature becomes unlinked, it
is added to the unlinked queue.

### Procedure {#procedure .heading3}

In this procedure, you specify the connection and link sets to be used
as input to the conflation process, set up conflation options, and
specify whether the output should go to a warehouse connection or to
queries.

1.  Select **Toolbox \> Conflation \> Conflate Data**.

2.  On the **Conflate Data** dialog box, select the link connection
    containing the link sets to be conflated.  This value is saved as a
    user preference.

3.  Select a link set.

    ![](o342202.png){#f342202 .hgdalloutputslinkedgeomediatemplate
    height="331" width="702" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  On the **Options** tab, if you want to output unlinked features from
    either connection or both connections to the conflated data, select
    **Connection 1** and/or **Connection 2**.

    ![](o342203.png){#f342203 .hgdalloutputslinkedgeomediatemplate
    height="331" width="702" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  If you are conflating linked linear to linear features, to output
    the entire geometry of a linked feature, select **Output the entire
    geometry of a linked feature**.

    OR

    If you want to output segments of a linked linear feature into the
    conflated output, select **Output segments of a linked feature**.
     Then select from the following options:

    - **Output unlinked segments of linked features from Connection
      1** - Outputs the unlinked segments of a linked linear feature
      from Connection 1 into the conflated output.  The unlinked
      segments are output in addition to the linked segment(s).  A
      connector vector is generated between linked segments and the
      unlinked segments.
    - **Output unlinked segments of linked features from Connection
      2** - Outputs the unlinked segments of a linked linear feature
      from Connection 2 into the conflated output.  The unlinked
      segments are output in addition to the linked segment(s).  A
      connector vector is generated between linked segments and the
      unlinked segments.
    - **Merge segmented features** - Merges segmented features in the
      conflated output.  The segments of linear features that were
      segmented by the linking process are merged back into a single
      feature.  If a connector vector is generated between a linked
      segment and unlinked segment, it is merged into the geometry to
      form a single feature rather than being output as a separate
      feature class.

6.  If you have not created any conflate data rules for the selected
    link set, select the **When no conflate data rules exists use**
    check box, and then select Connection 1 or Connection 2 to use as
    the source for each of the following:  feature class names, feature
    attributes, and geometry.

7.  On the **Output** tab, specify whether the conflated output should
    go to a set of queries (one per feature class) or to a warehouse
    connection.

    *If you select* **Queries***, the* **Queries description** *displays
    the date, time, and name of the selected link set (applies to all
    queries).  You can change the description by overtyping it.*

    ![](o342204.png){#f342204 .hgdalloutputslinkedgeomediatemplate
    height="331" width="702" vspace="0" hspace="0" align="bottom"
    border="0"}

8.  Click **OK**.

    *If you selected* **Queries** *in the previous step, the created
    geometries are output to queries with the same names as the feature
    classes being conflated.  If connector vectors are generated, they
    are output to a query called* **GMFConnectorVectors***.  If the
    query name already exists, a number is appended to the end of the
    query name.  The queries can be displayed in a map window to
    visualize the results of the conflation process.*

    *If you selected a warehouse connection in the previous step, the
    conflated data is output to that warehouse.*

    *If you created conflation rules with a non-integer (not a short,
    integer or Long data type) primary key from* **Connection 1** *or*
    **Connection 2** *on the* **Feature Class Match** *dialog box before
    GeoMedia Fusion version 6.1.2, the rules are no longer valid for the
    Data Integration and Validation tools. For existing link sets
    created on such invalid rules, the command would raise an
    informative message as shown below:*

Click [![](arrowright.gif){#i374410 .expandicon
border="0"}here](javascript:toggleBlock('374410') "Error and Log file for Conflate Data"){#h374410
.expandingblocktemplate target="_self"} to see an example of the message
and an example log file generated for the error.

::: {#d374410 .expandingblock style="display:none"}
![ConflateDataErrorMessageExample](o374408.png){#f374408
.hgdalloutputslinkedgeomediatemplate height="119" width="627" vspace="0"
hspace="0" align="bottom" border="0"}

The following is an example of the log file for this error:

`Beginning Conflate Data Processing 9/22/2011 11:31:07 AM...`{.monospace}

` Conflating Link Set1`{.monospace}

` The specified LinkRecordset doesn’t contain valid values for 'BlockedPassage' Feature ID.`{.monospace}

` Probably ‘Create Conflation Links’ command failed to populate these values due to non- integral data type of input feature primary key.`{.monospace}

` Run 'Create Conflation Links' to create valid LinkRecordset.`{.monospace}

`Ending Conflate Data Processing 9/22/2011 11:31:08 AM...`{.monospace}
:::
