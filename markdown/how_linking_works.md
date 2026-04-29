## How Linking Works {#t132279 .heading2}

**(Layout Window Only)**

Suppose you are producing a map in the layout window and you want to
include it in a change request that was created in Word. You are going
to update the map several times and want the change request to reflect
the latest updates. A good way to keep the updates current is to link
the layout sheet to the Word document and then periodically update the
link.

When you link to another document, the destination document stores the
information from the source document in a field code. You can then see
the linked information in the destination document.

### Creating a Link {#creating-a-link .heading3}

You can create links between documents as easily as you cut and paste
information. To create a link to an entire document, you can insert
information into the destination document with the **Object** command on
the **Insert** menu. This is convenient when you do not want to switch
away from the document in which you are currently working.

You can also link information by dragging and dropping the document from
the **Windows Explorer** or the software\'s **Explorer** into a layout
sheet in the layout window. You must press the **CTRL** + **Shift** keys
while dragging and dropping the document. If you do not press the keys,
the document is embedded.

To create a link to just part of a document, you can copy the
information in the source document and then use the **Paste Special**
command in the destination document to create the link. You must save
the document before the link is established. The software that created
both documents must support OLE.

### Reconnecting or Changing a Link {#reconnecting-or-changing-a-link .heading3}

When you move a document around or rename the source document, the links
in the destination document are sometimes broken. To reconnect the link
to the source document or change the link to another document, you can
click the **Links** command on the **Edit** menu.

### Updating a Link {#updating-a-link .heading3}

Suppose you linked revision notes in a Word document to your layout
sheet. You have revised your notes in Word since you first created the
link. You must now update the link in the layout sheet so that it
displays the latest revisions to your notes. You can specify whether the
updates happen automatically when you change the Word notes or if you
must manually update the link in the layout window. First, click the
**Links** command on the **Edit** menu and then, on the **Links** dialog
box, select the link you want to set. You can then click the
**Automatic** or **Manual** option. With **Automatic** set, the software
updates the links every time you open the GeoWorkspace. With **Manual**
set, the software updates the links only when you click the **Update
Now** button on the **Links** dialog box.

### Editing Linked Information {#editing-linked-information .heading3}

The best way to edit linked information is to change it in the source
document, not in the destination document where the information is
displayed.

### Breaking a Link {#breaking-a-link .heading3}

If you do not need to automatically update the information displayed in
the destination document, you can break the link with the **Links**
command on the **Edit** menu. Once the link is broken, the information
still appears in the destination document, but you cannot update the
information or reconnect the link. You must create a new link instead.

For more information, see the following topics:

- [Break a Link](break_a_link.htm "Break a Link"){#h132280 .jumptemplate
  target="_self"}
- [Change a Link](change_a_link.htm "Change a Link"){#h132282
  .jumptemplate target="_self"}
- [Link an Object](link_an_object.htm "Link an Object"){#h132284
  .jumptemplate target="_self"}
- [Insert Object
  Command](insert_object_command.htm "Insert Object Command"){#h132197
  .jumptemplate target="_self"}
