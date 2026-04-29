### Organizing Libraries {#t131815 .heading3}

**Library Organizer** provides the functionality to push (pull)
GeoWorkspace objects to (from) a repository called a **library** that is
attached to the active GeoWorkspace.  You can browse for connections,
the legend, queries, queues, searches, categories, style definitions,
and so forth.

Support for queues is limited to dynamic queues, which are displayed in
the dialog box treeviews on the **Library Organizer** dialog box.
 Static queues are thus not displayed in these treeviews.  Support for
queues also includes support for subqueues.  Subqueue objects are not
individually selectable but always move in and out of libraries with
their parent queues; thus, child subqueues are not displayed in the
treeviews

The command provides the functionality to copy objects from the active
GeoWorkspace to a read-write library or from a library to an active
GeoWorkspace.  (By default, when you copy objects, you overwrite an
existing object in the target space.)  In addition to copy, you can
append existing instances in the target space.  Objects can also be
deleted from or renamed in a read-write library.  You can select single
or multiple objects for copy from both the active GeoWorkspace and the
library.

Concerning compatibility of the library data store with the software,
the command informs you of the need to upgrade the schema while
connecting in read-write mode and in the case of failure to connect due
to forward incompatibility, as follows:

- When connecting in read-write mode, if the version of the library is
  lower than the schema version supported by the software, a message
  asks whether you want to upgrade the schema or not.  If the schema of
  the library is not upgraded, the library is opened in read-only mode.
- If the schema version of the library is higher than the version
  supported by the software, a message tells you that the library cannot
  be opened.

In copying to the library, it is possible that updating (that is,
overwriting) an existing object instance in the library has an
implication of version conflicts.  While overwriting an object instance
in the library, the command does the following:

If the object instance in the library is not updatable, then:

- In the case of single object copy, the command displays an error
  message.
- In the case of bulk mode, the command continues to copy the objects
  that are updatable, and displays an error message with the list of
  objects that are not copied after completing the copy process.

If a lower version of the object instance (or its references) in the
library is being updated, the command displays an error message as
needed and proceeds based on your response.

In copying from the library, if the object instance being copied is not
loadable, then:

- In the case of single object copy, the command displays an error
  message.
- In the case of bulk mode, the command continues to copy the objects
  that are loadable, and displays an error message with the list of
  objects that are not copied after completing the copy process.

Because a library can contain objects that are not version-compatible
with the version of object type currently registered on the target
system, this command displays overlay icons on the primary icons in both
the Library contents and the GeoWorkspace contents treeviews based on
the version compatibility status of the library objects, as follows:

- If the compatibility status is compatible or incomplete, no overlay
  symbol is displayed, indicating that the object is both loadable and
  updatable.
- If the compatibility status is compatible backward or incomplete
  backward, the updatable overlay symbol is displayed, indicating that
  the object is both loadable and updatable and requires user
  confirmation on update.
- If the compatibility status is incompatible, the incompatible overlay
  symbol is displayed, indicating that the object is neither loadable
  nor updatable.

### Compatibility Status {#compatibility-status .heading3}

The compatibility status of library objects determines whether the
library is available for load and/or update.  The status value and an
explanation of each follows.

*Incompatible* -- Indicates that the object in the library is neither
loadable nor updatable. This value is set if the object instance
satisfies any of the following conditions:

- The object instance stored in the library is unknown to the installed
  software.
- The version of the object instance stored in the library is greater
  than the version supported by the installed software.
- The object instance stored in the library has a "Required"
  relationship with a referenced object instance at any depth, and the
  referenced object instance is incompatible.

*Compatible* -- Indicates that the object in the library is both
loadable and updatable. This value is set if the object instance
satisfies all of the following conditions:

- The version of the object instance stored in the library is the same
  as the version supported by the installed software.
- There is no case in which the object instance stored in the library
  has a "Required" relationship with a referenced object instance at any
  depth, and the referenced object instance is something other than
  compatible.

*Compatible Backward* -- Indicates that the object in the library is
both loadable and updatable, but that an update will cause a version
upgrade of the object within the library. This value is set if the
object instance satisfies any of the following conditions:

- The version of the object instance stored in the library is less than
  the version supported by the installed software.
- The object instance stored in the library has at least one referenced
  object instance with a compatibility status of compatible backward.

*Incomplete* -- Indicates that the object in the library is both
loadable and updatable, but that one or more referenced objects cannot
be loaded or updated.  This value is set when it satisfies all of the
following conditions:

- The version of the object instance stored in the library conforms to
  the rules of the compatible status.
- The object instance stored in the library has a "Member" or "Optional"
  relationship with a referenced object instance at any depth, and the
  referenced object instance is incompatible.

*Incomplete Backward* -- Indicates that the object instance in the
library is both loadable and updatable, but that one or more referenced
objects cannot be loaded or updated, and that an update will cause a
version upgrade of the object within the library.  This value is set
when it satisfies all of the following cases:

- The version of the object instance stored in the library conforms to
  the rules of the compatible backward status.
- The object instance stored in the library has a "Member" or "Optional"
  relationship with a referenced object instance at any depth, and the
  referenced object instance is incompatible.

Object instances having any compatibility status other than incompatible
are both loadable and updatable. However, any attempt to overwrite the
library-resident object overwrites its content (including loss of
members for incomplete statuses), and upgrades its version.

Using the Library Organizer

1.  Select **Manage Data \> Libraries \> Library Organizer**.

2.  On the **[Library
    Organizer](library_organizer_dialog_box.htm "Library Organizer Dialog Box"){#h131816
    .jumptemplate target="_self"}** dialog box, select the appropriate
    library connection from the **Library connection** drop-down list to
    display the available objects in the **Library contents** box.

3.  Select the **Copy item with new name** option.

4.  Select one or more objects in the GeoWorkspace that **do not** exist
    in the active library; then click on the left-arrow (\<) button to
    copy to the active read-write library.

5.  Select one or more objects in the GeoWorkspace that already exist in
    the active library; then click on the left-arrow button to copy to
    the library.

    During the copy process, the status bar is updated.  All the
    selected objects are appended to the same position within the
    folders of the active read-write library as they occupied in the
    GeoWorkspace.

6.  Select the appropriate **If an item exists with the same name**
    option, **Copy with new name**, or **Overwrite**.

7.  Click **Select References** to select the items that are common to
    the library and the active GeoWorkspace.

8.  Click on the right-arrow (\>) button to copy the selected items to
    the same position within the folders of the active GeoWorkspace as
    they occupied in the library.

9.  Edit the objects as necessary.

10. Click the left-arrow (\<) button to copy the selected items back to
    the same position within the folders of the active read-write
    library as they occupied in the GeoWorkspace.

11. To delete, select one or more objects in the active library; then
    click **Delete**.

12. To rename, select one object in the active library; then click
    **Rename** to open the
    **[Rename](rename_dialog_box_(libraries).htm "Rename Dialog Box (Libraries)"){#h131820
    .jumptemplate target="_self"}** dialog box.

13. Type a new name (one that does not exist in the hosting collection
    of library); then click **OK**.  Note that the name should not
    contain the character '\|'(OR), and the length of the name should
    not exceed 255 characters.

14. Click **Close** to exit **Library Organizer**.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Libraries](131802.htm){target="_self"}                               |
|                                                                       |
| [Creating a New Library](creating_a_new_library.htm){target="_self"}  |
|                                                                       |
| [Creating a New Library                                               |
| Connection](creating_a_new_library_connection.htm){target="_self"}    |
|                                                                       |
| [Managing Library                                                     |
| Connections](managing_library_connections.htm){target="_self"}        |
+-----------------------------------------------------------------------+
