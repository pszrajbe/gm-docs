##### Mosaic Example {#t367177 .heading5}

The Mosaic function is often used to tile together two or more adjacent
DEMs, creating a single grid layer giving elevation data for the entire
area of interest.

![](o367688.png){#f367688 .hgdalloutputslinkedgeomediatemplate
height="208" width="600" vspace="0" hspace="0" align="bottom"
border="0"}

To use Mosaic, the input grid layers must:

- belong to the same Study Area; and,
- have the same data units.

When the **Mosaic** command is applied to grid layers that do not all
have the same data units, an error message results:

![](o367689.png){#f367689 .hgdalloutputslinkedgeomediatemplate
height="60" width="367" vspace="0" hspace="0" align="bottom" border="0"}

New input layer(s) must be created, with converted data values and
units. The map Calculator is used to convert data values, and the
Information window is used to assign new data units.

## Converting data values and assigning new units {#converting-data-values-and-assigning-new-units .heading2}

In this example, the input layer, which has elevation values expressed
in feet, can be used to create a new layer with elevation values in
meters.

## ![](o367690.png){#f367690 .hgdalloutputslinkedgeomediatemplate height="259" width="344" vspace="0" hspace="0" align="bottom" border="0"} {#section .heading2}

The calculator statement, constructed with the Calculator in Scientific
mode (View \> Scientific), does the following:

- multiplies each elevation value in the input layer by 0.3048, the
  factor for converting from feet to meters;
- adds 0.5 to each elevation value to ensure that when the result is
  truncated, it is rounded correctly to the nearest whole number;
- truncates the result to a whole number value and stores it as an
  integer.

When the calculator statement is executed, a new layer, with converted
data values, is created. Data units must still be assigned to the layer.
This is done with the map Information window.

![](o367691.png){#f367691 .hgdalloutputslinkedgeomediatemplate
height="217" width="218" vspace="0" hspace="0" align="bottom"
border="0"}

Data units are entered using the Data Units drop-down list. When the
layer is save, the new units become part of the layer information.

The new layer is now ready to use with the **Mosaic** command.

[Mosaic
Troubleshooting](mosaic-errors.htm "Mosaic Troubleshooting"){#h367687
.jumptemplate target="_self"}
