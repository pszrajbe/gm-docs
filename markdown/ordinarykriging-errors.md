##### Ordinary Kriging Troubleshooting {#t367105 .heading5}

Here are error messages that may be encountered while using this
command, and some suggested remedies:

### Error, the original map data units are not compatible with the units specified in the \"To\" modifier. {#error-the-original-map-data-units-are-not-compatible-with-the-units-specified-in-the-to-modifier. .heading3}

The \"To\" modifier in the error message refers to the **Output
precision** field in the dialogue box. Use the
**[Information](information-details.htm "Layer Information Window"){#h367436
.jumptemplate target="_self"}** command to determine the units of the
**Source layer** and ensure the **Output precision** units are
compatible.

### Error, negative or zero distance/resolution specified. {#error-negative-or-zero-distanceresolution-specified. .heading3}

The \"To\" modifier in the error message refers to the **Output
precision** field in the dialogue box, ensure a value greater than zero
is specified for this field.

### Error there are too many points in the input map for the kriging algorithm (maximum =1000). {#error-there-are-too-many-points-in-the-input-map-for-the-kriging-algorithm-maximum-1000. .heading3}

The number of known points in the input layer exceeds the maximum number
allowed. The ability of the algorithm to produce results in a reasonable
period of time is questionable. Either reduce the number points using
the **[Random Sample](random-details.htm "Random Sample"){#h367554
.jumptemplate target="_self"}** command, or use the
**[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"}**
interpolation command instead.

[Ordinary
Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453
.jumptemplate target="_self"}
