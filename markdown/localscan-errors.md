##### Local Scan Troubleshooting {#t367217 .heading5}

Below are the error message that can be posted while using this command,
with some suggested remedies:

### Error, \"Within\" distance given in units not compatible with map (which has no units specified). {#error-within-distance-given-in-units-not-compatible-with-map-which-has-no-units-specified. .heading3}

On the **Grid** tab, in the **Layer** panel, use the **Information**
command to change the units of the **Source** layer to match the units
specified in the **Window size** units option, or change the units in
the **Window size** option to match that of the **Source** layer.

### Error, \"Beyond\" distance given in units not compatible with map (which has no units specified). {#error-beyond-distance-given-in-units-not-compatible-with-map-which-has-no-units-specified. .heading3}

On the **Grid** tab, in the **Layer** panel, use the **Information**
command to change the units of the **Source** layer to match the units
specified in the **Beyond** units option, or change the units in the
**Beyond** option to match that of the **Source** layer.

### Error, exceeded maximum scanning distance (100 cell radius). {#error-exceeded-maximum-scanning-distance-100-cell-radius. .heading3}

Specify a **Window size** distance that is less than 100 cells (or its
equivalent in units).
