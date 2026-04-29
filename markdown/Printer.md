# Printer Object

           

Description

The Printer object provides the methods and properties that define and
control printing for the Document object.

Methods are available to print all of the Sheet objects of a Document
object, selected Sheet objects, a single Sheet object, and a rectangular
area of a document.

The Printer object also provides methods to display several dialogs that
are associated with printing functions.  Several properties are
available that control the printing definition and that retrieve
information about the Printer object.

When a Document object is first opened, all of the properties are
initialized to the settings that have been saved.  Printer property
settings can be saved by either of the following two procedures:

    - If a print command is selected from the GUI, the settings are
saved that are specified on the print dialog.

    - If the SaveSettings method of the Printer object is called, the
current settings of the Printer object are saved.

Note:  If neither of these events occur, the Printer object properties
are assigned with default values.

Remarks

To prevent Automation errors, define the DeviceName property for the
Printer object with a valid printer name.
