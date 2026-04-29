## SmartSnap Tolerances Dialog Box {#t132503 .heading2}

Select **Vector \> SmartSnap \> SmartSnap Tolerances** (GeoMedia
Professional and GeoMedia Advantage) to open the **SmartSnap
Tolerances** dialog box. This dialog box lets you define tolerances for
the locate or snap zone, the noise size, the open symbol size, and the
closed symbol size.

### Dialog Box Options {#dialog-box-options .heading3}

**Locate zone**

Specify the distance tolerance for raster and vector snaps. The distance
is measured in pixels. Selecting this button opens the **Options**
dialog box with the
**[SmartLocate](smartlocate_tab.htm "SmartLocate Tab"){#h130912
.jumptemplate target="_self"}** tab selected. This is the same setting
that defines the locate zone when highlighting or selecting a feature.
Changing the locate zone when defining snap tolerances also changes the
locate zone for highlighting or selecting a feature. A preview box to
the right of the button displays the cursor based on the locate
tolerance setting. A change in the tolerance modifies the graphic
displayed in the preview box.

**Noise size**

Specify the size of small raster elements to be ignored when snapping to
raster data. To determine the tolerance, you should measure across any
pieces of raster data considered to be noise. The tolerance is measured
in the defined GeoWorkspace distance units as defined on the **Units and
Formats** tab of the **Options** dialog box; for example, when the
tolerance is set to a value that is equivalent to two pixels, any
isolated clump of raster data that is less than or equal to two pixels
wide is ignored during snapping.

**Open symbol size**

Specify the tolerances for snapping to open raster symbols. These are
raster symbols that contain holes, for example, a circle. A raster image
can have multiple open symbols of varying sizes. The tolerances indicate
the largest and smallest size of the holes of the open symbols that
SmartSnap detects.

**Minimum**

Specify the diameter of the smallest hole of a raster symbol to be
considered for snapping. The value is in GeoWorkspace distance units.

**Maximum**

Specify the diameter of the largest hole of a raster symbol to be
considered for snapping. The value is in GeoWorkspace distance units.

**Closed symbol size**

Specify the size of closed (solid) raster symbols. A raster image can
have multiple closed symbols of varying sizes. The tolerances indicate
the largest and smallest size of closed symbols that SmartSnap detects.

**Minimum**

Specify the minimum diameter of the smallest symbol in GeoWorkspace
distance units. This diameter represents the smallest symbol that will
be recognized by SmartSnap.

**Maximum**

Specify the maximum diameter of the largest symbol in GeoWorkspace
distance units. This diameter represents the largest symbol that will be
recognized by SmartSnap.

**Define**

Select one of the **Define** buttons to define tolerances by clicking
two points in a map window. Once selected, the **SmartSnap** dialog box
closes and you are prompted to define the tolerances interactively in
the active map window.

**Units**

The units displayed for each tolerance value are the GeoWorkspace
distance units.
