##### Validating Attributes {#t341659 .heading5}

After you have created attribute validation rules in **Manage Rules**,
use this procedure to select the rules to apply, and the feature classes
against which to apply the rules.  You have the option to output the
features that do not pass the rules to a [![](arrowright.gif){#i386656
.expandicon border="0"}static
queue](javascript:toggleBlock('386656') "Clearing QE tables workflow"){#h386656
.expandingblocktemplate target="_self"} and/or to a log file.

::: {#d386656 .expandingblock style="display:none"}
All Static Queue table reference/metadata is stored in the **GQueue**
table, as shown in the image below. The Static Queue table name entries
are in the **Queue Name** column. If you remove or delete these static
queues by manually editing the warehouse, the metadata in the GQueue
table is not deleted. However, if you delete the static queue from the
GeoMedia professional Queued Edit control, the metadata is created
properly.

![QE Issue](o376960.png){#f376960 .hgdalloutputslinkedgeomediatemplate
height="167" width="473" vspace="0" hspace="0" align="bottom"
border="0"}
:::

### Procedure {#procedure .heading3}

1.  Select **Toolbox \> Attribution Validation \> Validate Attributes**.

2.  On the **Validate Attributes** dialog box, select a rules connection
    that contains rule sets.  The rules connection is saved as a user
    preference.

    ![](o341909.png){#f341909 .hgdalloutputslinkedgeomediatemplate
    height="391" width="433" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Select the rule set to validate.  The rule set is saved as a user
    preference.

4.  In the **Rules to apply** box, select the check boxes beside the
    rules you want to apply.

    ![](o341910.png){#f341910 .hgdalloutputslinkedgeomediatemplate
    height="181" width="402" vspace="0" hspace="0" align="bottom"
    border="0"}

    Note that you can highlight a rule and hover the cursor over the
    rule to see the associated attribute filter or multi-value filter.

    Note also that you can click **Select All** to check all of the
    boxes, or click **Unselect All** to uncheck all of the boxes.

5.  Click the **Feature Selection** tab.

6.  Select the feature classes to execute the rules against.  You can
    select the feature classes from the active map legend (as shown in
    the following picture), or from the current warehouse connection.
     Note that you can use **Select All** to check all of the boxes, or
    **Unselect All** to uncheck all of the boxes.

    ![](o341911.png){#f341911 .hgdalloutputslinkedgeomediatemplate
    height="391" width="433" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  If you selected **Connection** in the previous step, and if you want
    to apply a spatial filter to the selected feature classes, click
    **Use spatial filter that defines an area of interest**, and select
    the area of interest from the drop-down list.

8.  Click the **Output** tab.

    ![](o341912.png){#f341912 .hgdalloutputslinkedgeomediatemplate
    height="391" width="433" vspace="0" hspace="0" align="bottom"
    border="0"}

9.  If you want to output the results to a queue, follow these steps:
    1.  Select the **Output result to static queue** check box.  The
        check box value is saved as a user preference.
    2.  Select the connection to which the queue will be output.
    3.  Accept the default queue name of **AttributeQueue**, or overtype
        it if you want the queue to have a different name.

10. If you want to output the results to a log file, follow these steps:
    1.  Select the **Output result to log file** check box.  The check
        box value is saved as a user preference.
    2.  Type a file path and file name in the **Log file** field, or use
        the **Browse** button to specify the folder and file name.  The
        log file name is saved as a user preference.
    3.  If you want the log file to display in the default text editor
        when processing is complete, select the **View log file** check
        box.  The check box value is saved as a user preference.
    4.  If you want the log file to include the attribute names and
        values for the feature classes that fail a rule, select the
        **Show detailed attribute values** check box.  The check box
        value is saved as a user preference.

11. Click **OK**.

    *The selected feature classes are validated against the selected
    rules.*

    **Result Examples**

    The following examples show the possible results if an attribute
    filter was defined for the \"States\" feature class that stated
    **ANNULSNOW \> 0 AND ANNULSNOW \< 100**.

    **Results in Queued Edit:  A static queue of features that did not
    pass the rule (which includes the states of Florida, Maine, and New
    Hampshire) is opened.  The first state displays in the Queued Edit
    Map Window.**

    ![](o341913.png){#f341913 .hgdalloutputslinkedgeomediatemplate
    height="378" width="764" vspace="0" hspace="0" align="bottom"
    border="0"}

    **Results in log file:**  A log file is created that contains the
    attribute names and values for the features that failed the rule,
    and a processing summary.  (This example does not show the detailed
    results.)

    ![](o341914.png){#f341914 .hgdalloutputslinkedgeomediatemplate
    height="753" width="411" vspace="0" hspace="0" align="bottom"
    border="0"}
