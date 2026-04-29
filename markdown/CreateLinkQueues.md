#### Create Link Queues {#t341709 .heading4}

**Create Conflation Link Queues** allows you to create the conflation
queues so that you can review and edit the individual linked features in
a link set created by Create Conflation Links.  **Create Conflation Link
Queues** creates eight queues for the selected link set.  For each of
the four types of feature geometry (area, line, point, and text), two
queues are created:  one for linked features and one for unlinked
features.  The **Queued Edit** control displays so that you can select
the queues for review in the Queued Edit Map Window.  The first queue
that contains an item becomes the active queue.  If all queues are
empty, there is no active queue.

When the command starts, it checks to see if any conflation queues exist
in the Queued Edit query folder.  If queues exist, each linked queue is
checked to see if any items in the queue are marked for deletion.  These
items are removed from the queue.  If the feature becomes entirely
unlinked, it is added to the unlinked queue.

![](o342158.png){#f342158 .hgdalloutputslinkedgeomediatemplate
height="243" width="756" vspace="0" hspace="0" align="bottom"
border="0"}

The exception to this is if you select the **Multi-linked features
only** option while creating link queues; in that case, four queues are
created.\
 \
![](o342159.png){#f342159 .hgdalloutputslinkedgeomediatemplate
height="184" width="756" vspace="0" hspace="0" align="bottom"
border="0"}
