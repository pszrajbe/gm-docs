#### Resolution Tab {#t341857 .heading4}

This tab displays when you click **Default Parameters** on the
**Add/Modify Edge Match Rules** dialog box, and then click the
**Resolution** tab.

### Tab Options {#tab-options .heading3}

**Adjustment weights**

**Feature class 1 weight**

The amount of influence Connection 1 has in determining merge points.
 The sum of this field and the **Feature class 2 weight** field equals
100.  Assigning a value to either of these fields causes the other field
to adjust accordingly.

**Feature class 2 weight**

The amount of influence Connection 2 has in determining merge points.
 The sum of this field and the **Feature class 1 weight** field equals
100.  Assigning a value to either of these fields causes the other field
to adjust accordingly.

**Adjustment Distance**

The distance that dictates how far along a line the adjustment of its
geometry should occur.  This parameter is displayed in the distance
units set on the **Units and Formats** tab of the **GeoWorkspace
Coordinate System** dialog box.

**Use \_\_\_ times the XY separation distance as the default adjustment
distance**

If you want to use a multiple of the XY separation distance to be used
as the default adjustment distance for edge matching features, click the
radio button and type a multiplier.
