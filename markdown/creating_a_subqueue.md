##### Creating a Subqueue {#t115237 .heading5}

You can create a **subqueue** for any queue.  A subqueue is a
user-defined subset of a queue.  The items in the subqueue remain in the
parent queue.  If you delete the parent queue, the subqueues are also
deleted.  Subqueues are the same type of queue as parent queues.  That
is, if the parent queue is dynamic, the subqueue is dynamic; if the
parent queue is static, the subqueue is static.  As with parent queues,
dynamic subqueues are designated on the **Queued Edit** control by a
yellow icon; static subqueues are designated by a white icon. Subqueues
can be created for queues but not for subqueues.  When you create a
subqueue, it becomes the active queue.

Procedure

1.  Click **Additional Commands**, and select **Create subqueue**.

    ![](o115238.png){#f115238 .hgdalloutputslinkedgeomediatemplate
    height="163" width="313" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  On the **Create Subqueue** dialog box, select a queue from the
    **Queue name** treeview.

3.  Enter a name for the subqueue, and press TAB.

    ![](o115239.png){#f115239 .hgdalloutputslinkedgeomediatemplate
    height="248" width="254" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  If you want to generate the subqueue based on an attribute filter,
    define the filter as follows:

5.  In the **Create subqueue by** box, select **Attribute filter**.

6.  Click **Define**.

7.  On the **[Filter](filter_dialog_box.htm "Filter Dialog"){#h115175
    .jumptemplate target="_self"}** [dialog
    box](filter_dialog_box.htm "Filter Dialog"){#h115175_2 .jumptemplate
    target="_self"}, select an attribute, and click the down arrow below
    the **Attributes** box to place the value in the **Filter** box.

8.  Select an operator from one of the **Operators** buttons or from the
    drop-down list.  If you use the drop-down list, click the down arrow
    below the operators.

9.  Click **Show Values**, or type a known value.

10. If you selected **Show Value**s, select one of the displayed values,
    and click the down arrow below the **Values** box.

11. When the expression is complete, click **OK**.

    ![](o115240.png){#f115240 .hgdalloutputslinkedgeomediatemplate
    height="339" width="505" vspace="0" hspace="0" align="bottom"
    border="0"}

12. If you want to generate the subqueue based on a spatial filter,
    select the spatial filter as follows:

13. In the **Create subqueue by** box, click **Spatial filter**.

14. Select a spatial filter from the drop-down list.

15. Click **OK**.

16. On the **Create Subqueue** dialog box, click **OK**.

    The subqueue is created and becomes the active queue.  It is added
    to the **Queued Edit** control treeview as a member of its parent
    queue.

    ![](o115241.png){#f115241 .hgdalloutputslinkedgeomediatemplate
    height="139" width="256" vspace="0" hspace="0" align="bottom"
    border="0"}

+----------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                         |
|                                                                                  |
| [Additional Commands](115233.htm){target="_self"}                                |
|                                                                                  |
| [Deleting a Queue](deleting_a_queue.htm){target="_self"}                         |
|                                                                                  |
| [Displaying Queue Statistics](displaying_queue_statistics.htm){target="_self"}   |
|                                                                                  |
| [Deleting Queue Items by                                                         |
| Status](deleting_queue_items_by_status.htm){target="_self"}                      |
|                                                                                  |
| [Using the Queued Edit QuickStatus Dockable                                      |
| Control](using_the_queued_edit_quickstatus_dockable_control.htm){target="_self"} |
|                                                                                  |
| [Sorting a Queue](sorting_a_queue.htm){target="_self"}                           |
+----------------------------------------------------------------------------------+
