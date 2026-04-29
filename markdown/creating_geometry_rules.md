##### Creating Geometry Rules {#t341674 .heading5}

This procedure shows you how to use Automated Validation to create and
execute geometry rules.  You create the rules individually and save them
as a single rule set file.  When you execute the rule set, the rules
execute individually, in order by number.  You can choose to execute all
of the rules, or you can select a subset of rules for execution.  Upon
completion of each rule, the status on the **Automated Validation**
dialog box updates to indicate completion and the number of items
created in the dynamic queue.

During this procedure, you have the option of selecting a set of
features to be validated, and saving the set to an XML file.  This
allows you to specify the XML file name the next time you run Automated
Validation rather than reselect the individual features.  In the same
way, you can select a set of anomalies to validate against, and save the
set of anomalies to an XML file.

There is also an option to display a log file of the processing results.
 If you choose this option, the log file displays in your default text
editor.

### Procedure {#procedure .heading3}

1.  Select **Toolbox \> Geometric Validation \> Automated Validation**.

    ![](o342006.png){#f342006 .hgdalloutputslinkedgeomediatemplate
    height="356" width="697" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  If you want to begin creating a new rule set, click **New
    Geometry**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} A rule set can be
    any combination of geometry and connectivity rules.

    OR

    If you want to add a rule to an *existing* rule set file, follow
    these steps:

    1.  Click **Load Rule Set**.

    2.  On the **Load Rule Set** dialog box, select a file type and file
        name, and click **Open**.

        The **Automated Validation** dialog box is populated with the
        rules in the rule set.

    3.  Click **New Geometry**.

3.  On the **New Geometry Rule** dialog box, type a unique name for the
    rule.

    ![](o342017.png){#f342017 .hgdalloutputslinkedgeomediatemplate
    height="292" width="327" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Click the **Properties** button next to **Query Names file** to
    select the features to validate.

5.  On the **Query Names File Properties** dialog box, select the
    features for validation.

    ![](o342018.png){#f342018 .hgdalloutputslinkedgeomediatemplate
    height="338" width="414" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}  If you want to
    load a predefined XML file (that was created as shown in the next
    four steps) containing the features to validate, click **Load**.  On
    the **Load Query Names From File** dialog box, select an XML file,
    and click **Open**.

6.  Click **OK**.

7.  On the **Save Query Names File As** dialog box, save the file as
    follows:

    - Select the folder where you want to save the file.  (The default
      folder is *Warehouses*.)  The folder location and name are saved
      as a user preference.
    - In the **File name** field, type a name for the file.
    - Click **Save**.

    *The selected features are saved in an XML file.*

8.  Click the **Properties** button next to **Anomaly Definitions file**
    to select the types of anomalies to validate against.

9.  On the **Geometry Anomaly Definitions File Properties** dialog box,
    select the types of anomalies you want Automated Validation to find.
     (The Standard anomalies are selected by default.)

    ![](o342019.png){#f342019 .hgdalloutputslinkedgeomediatemplate
    height="328" width="437" vspace="0" hspace="0" align="bottom"
    border="0"}

10. If you want to edit the properties of an anomaly, select the anomaly
    by highlighting it in the treeview.  Then double click the current
    value in the **Anomaly properties** grid, and overtype it.

11. In the **Units** area, if you do not want to use the default units
    of measurement for the properties, select the units to be used for
    the **Area**, **Linear**, and **Z (Height)** values.

    ![](o341955.png){#f341955 .hgdalloutputslinkedgeomediatemplate
    height="55" width="434" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The default units
    are the units that are set in GeoMedia Professional on the
    **GeoWorkspace Coordinate System** dialog box **Units and Formats**
    tab.  You can use the **Units** fields on the **Anomalies** tab to
    override the defaults.  If you override the defaults, the new units
    are used in the anomaly detection calculation; however, the
    displayed **Value** does not change.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you change the
    units during this procedure, the new units are saved as a user
    preference.

12. If the anomaly has an **Auto correct** field and you want to change
    the value, click the drop-down arrow in the **Auto correct** field,
    and select the new value.

    ![](o341954.png){#f341954 .hgdalloutputslinkedgeomediatemplate
    height="104" width="155" vspace="0" hspace="0" align="bottom"
    border="0"}

13. Click **OK**.

14. On the **Save Anomaly Definitions File As** dialog box, save the
    file as follows:

    - Select the folder where you want to save the file.  (The default
      folder is *Warehouses*.)  The folder is saved as a user
      preference.
    - In the **File name** field, type a name for the file.
    - Click **Save**.

    *The selected features are saved in an XML file.*

15. Select the connection to which the dynamic queue will be output.

16. In the **Queue Name** field, type a name for the queue.

17. Click **OK**.

18. Click **OK** on the **New Geometry Rule** dialog box.

    *The* **Automated Validation** *dialog box displays with the new
    rule in the* **Rules to apply** *grid*.

19. Repeat this procedure to add more rules as needed.

20. If you want to rename a rule, double click the rule name in the
    **Rules to apply** grid, and overtype the name.

21. If you want to remove a rule, select the rule in the **Rules to
    apply** grid, and click **Remove**.

22. If you want to save the rule set for later processing, click **Save
    Rule Set** and save the file as follows:

    - Select the folder in which you want to save the file.  (The
      default folder is *Warehouses*.)  The folder location and name are
      saved as a user preference.
    - In the **File name** field, type a name for the file.
    - Click **Save**.

    *The selected rules are saved in an XML file.*

23. On the **Automated Validation** dialog box, select the check boxes
    of the rules you want to execute.

    ![](o342020.png){#f342020 .hgdalloutputslinkedgeomediatemplate
    height="213" width="501" vspace="0" hspace="0" align="bottom"
    border="0"}

24. If you want to specify a folder destination and a file name for the
    log file other than the default of *\\warehouses\\Validation.log*,
    or if you want to turn off the display of the log file, click the
    **Log** tab.

    ![](o342012.png){#f342012 .hgdalloutputslinkedgeomediatemplate
    height="356" width="697" vspace="0" hspace="0" align="bottom"
    border="0"}

    Enter a file path and file name for the log file.  Deselect the
    **View log file** check box if you do not want the log file to
    display after Automated Validation runs.

25. If you want to append the results of the rule being executed to a
    new, dynamic, geometry queue rather than the queue specified in the
    rule, click the **Override Queues** tab.

    ![](o342013.png){#f342013 .hgdalloutputslinkedgeomediatemplate
    height="356" width="697" vspace="0" hspace="0" align="bottom"
    border="0"}

    Select the **Override geometry queues** check box.  You can allow
    the default queue name of **Queue of Anomalies**, or you can
    overtype the default with a new name.  If you enter the name of an
    existing queue, the queue name will be appended with a number until
    a unique queue name is created.

26. Click **Apply** to validate features.

27. If you have made changes since the last save, or have not yet saved,
    the following message displays.

    ![](o537418.png){#f537418 .hgdalloutputslinkedgeomediatemplate
    height="171" width="482" vspace="0" hspace="0" align="bottom"
    border="0"}

    Click **Yes**.

28. On the **Save Rule Set** dialog box, save the file as follows:

    - Select the folder in which you want to save the file.  (The
      default folder is *Warehouses*.)  The folder location and name are
      saved as a user preference.
    - In the **File name** field, type a name for the file.  The file
      name is saved as a user preference.
    - Click **Save**.

    *The selected rules are saved in an XML file.*

    *Automated Validation begins validating features.  When processing
    is complete, the* **Status** *on the* **General** *tab is updated
    to* **Successful.  The Anomalies** *column displays the name of the
    queue (in this example below*, **gq1**) *and the number of anomalies
    found (in the example below*, **140**).

    ![](o342021.png){#f342021 .hgdalloutputslinkedgeomediatemplate
    height="56" width="495" vspace="0" hspace="0" align="bottom"
    border="0"}

    *If the* **View log file** *option was selected, the processing
    results are displayed in the text editor.*

    ![](o342022.png){#f342022 .hgdalloutputslinkedgeomediatemplate
    height="143" width="342" vspace="0" hspace="0" align="bottom"
    border="0"}
