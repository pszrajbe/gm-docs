# Application Object

### Description

The **Application** object represents a single instance of GeoMedia. The
**Application** object contains methods and properties to control the
application through automation. Methods for the **Application** object
provide the following controls:

- Create a new workspace or open an existing workspace.
- Read from and write to the status bar.
- Enable, handle, and disable interrupt processing.
- Start, update, and terminate the progress bar.
- Start and terminate the wait cursor.
- Exit the application.

Properties for the **Application** object provide the following
information and controls:

- Specify the default file path and the current file path.
- Specify the application window\'s height, width, left offset, and top
  offset.
- Hide or display the application window.
- Return the name, version, and the complete name (including path) for
  the application and the active window in the application.
- Set the caption text.
- Extend the Preference Set and Units Of Measure automation to the
  application.
- Extend the document and windows automation to the application.
- Extend the accelerators, categories, toolbars, and menu bars
  automation to the application.

### Remarks

The **Application** object is the top-level object. Automation controls
for various functions (such menu bars) extend to the **Application**
object through dispatch pointers. These pointers are returned through
some of the properties of the **Application** object.
