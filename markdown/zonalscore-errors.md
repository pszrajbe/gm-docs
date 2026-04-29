##### Zonal Score Troubleshooting {#t367225 .heading5}

Below are the error message that can be posted while using this command,
with some suggested remedies:

### Error, the data type of the zone map must be fixed point. Floating-point zone maps are not allowed. {#error-the-data-type-of-the-zone-map-must-be-fixed-point.-floating-point-zone-maps-are-not-allowed. .heading3}

Use the **Trunc** function in the **Calculator** command to convert the
**Source** layer to fixed-point values or multiply the **Source** layer
by a value sufficient to remove all decimal places.
