##### Detecting Void Areas {#t341670 .heading5}

### Procedure {#procedure .heading3}

1.  Select **Toolbox \> Geometric Validation \> Detect Void Areas**.

    ![](o342000.png){#f342000 .hgdalloutputslinkedgeomediatemplate
    height="410" width="443" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  In the **Detect void areas in** treeview, select the feature
    classes, queries, and/or select set, if one is defined, to be
    checked for void areas.

    Optionally, if you have previously used the **Save As** button on
    this tab to save a set of selected feature classes to an XML
    document (as described in the following step), you can click
    **Load** to load the file.  On the **Load Query Names From File**
    dialog box, select an XML document, and click **Open**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} When the XML file
    loads, all feature classes with names corresponding to names saved
    in the XML will be selected regardless of the connection.

3.  If you want to save the current selections to an XML document, click
    **Save As**.  On the **Save Query Names File As** dialog box, enter
    a file name, and click **Save**.

4.  Click the **Output** tab.

    ![](o342001.png){#f342001 .hgdalloutputslinkedgeomediatemplate
    height="410" width="443" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Select the connection to which the static queue will be output.  The
    initial default is the first rules connection.

6.  Type a name for the queue, or accept the default.  The initial
    default is **VoidAreasQueue**. The default name increments by one
    each time you process for void areas; for example,
    **VoidAreasQueue1**, **VoidAreasQueue2**, and so on.

7.  Click **OK**.

    *A queue of void areas is created and opened in Queued Edit.*

    ![](o342002.png){#f342002 .hgdalloutputslinkedgeomediatemplate
    height="378" width="766" vspace="0" hspace="0" align="bottom"
    border="0"}

    *If no void areas are found, an empty queue is created in Queued
    Edit.*
