##### Viewshed Troubleshooting {#t367320 .heading5}

Here are error messages that may be encountered while using this
command, and some suggested remedies:

### Error, the elevation map (Over) does not have proper units of measure (data units). {#error-the-elevation-map-over-does-not-have-proper-units-of-measure-data-units. .heading3}

Use the **Information** command for all specified layers and ensure both
the cell resolution and data units of measure are compatible.

### Error, there are no VOID cells in the target map. {#error-there-are-no-void-cells-in-the-target-map. .heading3}

The target layer \"viewer-layer\" should be composed of at least one
non-VOID \"viewer\" cell and one VOID \"viewable\" cell. The areas of
the surface layer to be viewed should have corresponding VOID cells in
the \"viewer-layer\".

### Error, there are no non-VOID cells (viewers) in the target map. {#error-there-are-no-non-void-cells-viewers-in-the-target-map. .heading3}

The target layer \"viewer-layer\" should be composed of at least one
non-VOID \"viewer\" cell and one VOID \"viewable\" cell. The points from
which the viewshed is to be determined should have non-VOID values in
the \"viewer-layer\".

### Error, the obstruction map (Through) does not have proper units of measure (data units). {#error-the-obstruction-map-through-does-not-have-proper-units-of-measure-data-units. .heading3}

Use the **Information** command for all specified layers and ensure both
the cell resolution and data units of measure are compatible.
