##### Area Troubleshooting {#t367374 .heading5}

Here are error messages that may be encountered while using this
command, and some suggested remedies:

### Error, the elevation map has no data units. {#error-the-elevation-map-has-no-data-units. .heading3}

Ensure that a layer has been specified, such as a DEM, where each cell
has a value representing that cell\'s elevation in the **Over surface
area** field.

### Error, because this map has no units of measure specified with the cell resolution, it is not possible to create a map with units of measure other than \"Cells\". {#error-because-this-map-has-no-units-of-measure-specified-with-the-cell-resolution-it-is-not-possible-to-create-a-map-with-units-of-measure-other-than-cells. .heading3}

Area measures other than \"Cells\" rely on knowing how large a cell is.
Use the **Information** command and ensure that the cell resolution has
been specified.
