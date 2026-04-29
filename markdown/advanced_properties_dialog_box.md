## Advanced Properties Dialog Box {#t131927 .heading2}

This dialog box, accessed from the **[Geocode
Addresses](geocode_addresses_dialog_box.htm "Geocode Addresses Dialog Box"){#h131923
.jumptemplate target="_self"}** dialog box, lets you specify the minimum
match score and offset distance for geocoding addresses.

### Dialog Box Options {#dialog-box-options .heading3}

**Minimum match score**

Enter the value that determines if an address has been successfully
matched.  This number must be in the range 0 to 100.  If a match
operation obtains a match score of at least this value, the match status
is displayed as **Matched**.  If the match score obtained is less than
this value, the match status contains descriptive text detailing the
mismatch.  The default value is 100.

**Offset distance/unit**

Enter the offset value.  The default value is 2 meters.  Offset is not
used for intersection or rooftop geocoding.  The **Units** drop-down
list contains all available linear units.
