##### Group Troubleshooting {#t367074 .heading5}

Here are error messages that may be encountered while using this
command, and some suggested remedies:

### Error, expecting number and found VOID. {#error-expecting-number-and-found-void. .heading3}

The **Into** and **By** options accept only numbers, VOID is not a
number. Change the modifier parameter to a number.

### Error, expecting fixed-point number and found floating-point number with \"Into\"modifier. {#error-expecting-fixed-point-number-and-found-floating-point-number-with-intomodifier. .heading3}

Use a fixed-point value with the **Into** option. The command will not
accept partial groups.

### Error, the map contains no numeric values (all VOID). {#error-the-map-contains-no-numeric-values-all-void. .heading3}

This command is not appropriate for grid layers of all VOID.

### Error, there are more groups requested than there are zones in the map. {#error-there-are-more-groups-requested-than-there-are-zones-in-the-map. .heading3}

Check that the correct number of groups has been entered. On the
**Grid** tab, in the **Layer** panel, click **Layer \>** **Information**
to determine how many zones there are in the layer.
