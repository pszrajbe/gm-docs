##### Creating Link Queues {#t341711 .heading5}

As you review the items in the queues created by **Create Conflation
Link Queues**, use the **Status Review/Update** field to change the
status of the features from **Not Reviewed** to **Accepted** or
**Deleted** as needed.   If you leave a feature\'s status as **Not
Reviewed**, Conflate Data will treat the feature as if the status were
**Accepted**.

During the Creating Link Queues procedure, you can select options to
display link zones and to review multi-linked features only.

### Display Link Zones {#display-link-zones .heading3}

If you selected the Output link zones option in **Create Conflation
Links**, you can select the **Display link zones** option in Create Link
Queues to display them in the Queued Edit Map Window.  Link zones are
shown in the following example.

![](o342161.png){#f342161 .hgdalloutputslinkedgeomediatemplate
height="283" width="426" vspace="0" hspace="0" align="bottom"
border="0"}

### How Conflation Queues Types are Represented in Queued Edit {#how-conflation-queues-types-are-represented-in-queued-edit .heading3}

Conflation queues can be linked, unlinked, or multi-linked.  Queued Edit
uses styles to represent each type of queue.  For information on the
default style definitions or to find out how to change the defaults, see
Default Styles in Conflation / Create Conflation Link Queues.

### Procedure {#procedure .heading3}

1.  Select **Toolbox \> Conflation \> Create Queues**.

2.  On the **Create Conflation Links Queues** dialog box, select a
    **Links connection** that contains a link set created by Create
    Conflation Links.  The selection is saved as a user preference.

3.  In the **Select a link set** box, select the link set you want to
    review.

    ![](o342162.png){#f342162 .hgdalloutputslinkedgeomediatemplate
    height="308" width="686" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  (Optional)  If you selected **Output link zones** during the Create
    Conflation Links process for the selected link set and you want to
    display the link zones in the Queued Edit Map Window, select
    **Display link zones**.

    ![](o342163.png){#f342163 .hgdalloutputslinkedgeomediatemplate
    height="47" width="141" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  (Optional)  If you want to review only the features in Connection 1
    that are linked to multiple features in Connection 2, select
    **Multi-linked features only**.

    ![](o342164.png){#f342164 .hgdalloutputslinkedgeomediatemplate
    height="49" width="145" vspace="0" hspace="0" align="bottom"
    border="0"}

6.  If you want to delete a link set, select the link set and click
    **Delete Link Set**.

7.  Click **OK**.

    *Queues are created.  The* **Queued Edit** *control displays.*

    ![](o342165.png){#f342165 .hgdalloutputslinkedgeomediatemplate
    height="57" width="554" vspace="0" hspace="0" align="bottom"
    border="0"}

8.  Select one of the queues for review.

    ![](o342158.png){#f342158 .hgdalloutputslinkedgeomediatemplate
    height="243" width="756" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you are working
    with a linear linked queue (GMFLinear_Linked) and if you want to see
    an analysis of the linear link queue, you can use [Linear Link
    Quality
    Analysis](348500.htm "Linear Link Quality Analysis"){#h349048
    .jumptemplate target="_self"}. If you want to zoom in on the start
    and end of the feature, you can use [Linear Link
    Zoom](348499.htm "Linear Link Zoom"){#h348958 .jumptemplate
    target="_self"}.

9.  If you want to add features to the link database, see [Adding
    Links](AddLinks.htm "Add Links"){#h342172 .jumptemplate
    target="_self"}.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} This function is
    not available for multi-linked queues.  Only features that have
    rules can be manually added into the linked database.
