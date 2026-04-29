### Enabling Conditions {#t158743 .heading3}

GeoMedia-based applications support a standard set of enabling tests.
This support assumes that most commands have similar requirements for
being enabled or disabled. For example, object-action commands want to
know whether the select set of the active view is empty, or whether the
active view is a Map View or Data View. This method of registering
conditions checks the common conditions once. Then the method applies a
mask of current conditions against a mask of registered command
requirements for every command on the ribbon.

## Dialog Box Options {#dialog-box-options .heading2}

GeoMedia supports a standard set of enabling tests. If the standard
enabling tests are sufficient for the command, select the desired
enabling conditions from the list.

If these tests are not sufficient and custom code is required for
enabling/disabling the command, choose '**Custom enabling
requirements'**. The application framework calls the command server's
CanEnable method if the Graphical User Interface (GUI) element
associated with this command needs to be updated.
