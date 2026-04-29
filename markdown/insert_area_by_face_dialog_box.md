## Insert Area by Face Dialog Box {#t131572 .heading2}

Select **Home \> Edit \> Insert \> Area by Face \> Insert Area by Face**
(GeoMedia Professional and Advantage tiers) to open the **Insert Area by
Face** dialog box. This dialog box lets you select the feature class for
the features to be created and the hole processing option.

### Dialog Box Options {#dialog-box-options .heading3}

**Output features to**

Specify the area/compound feature class from connections, reference
features, or categories by selecting from the list of those from
writable warehouse connections.

**Hole Processing Option**

Specify whether or not to include holes in the resulting area feature. A
hole can be formed by geometry from any other features that form a
polygon within the interior of the selected region.

**Ignore holes**

Select to ignore holes and not to include them in the constructed area
features.

**Include holes**

Select to include holes in the constructed area features.

**Include holes as features**

Select to specify that any geometry that forms a polygon inside another
area will become an area feature as well, but it will be a hole in the
containing feature.
