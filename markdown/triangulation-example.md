##### Triangulation Example {#t367102 .heading5}

Processing is divided in to four phases. The first is processing
geometries. The second is creating the TIN model surface. The third is
creating a mask map, which is optional. The last is sampling the TIN
model surface to create a grid layer. Each stage is indicated in the
GeoMedia status bar and shows an estimated progress indicator.

### Processing geometries {#processing-geometries .heading3}

The geometries are converted to points and added to the TIN model during
this phase. The record sets are added in the order listed on the
**Source features** grid. The points are added in the same order they
are stored in those record sets. The order matters, because points that
are closer than the positional tolerance to another point will be
discarded.

### Creating TIN surface {#creating-tin-surface .heading3}

After all points have been added to the TIN, a surface is created by
forming triangles from the points. The surface is formed based on the
point type and maximum edge length. This can create a surface with an
irregular edge or holes.

### Create Mask Map {#create-mask-map .heading3}

Before sampling the TIN surface a mask map is created by the **Use
clipping features** from the **Clipping features** treeview. This is
done by rasterizing all selected features and using a cover operation to
join them in to a single map. The mask map is optional and will only be
created if the **Use clipping features** check box is checked.

### Sampling TIN surface {#sampling-tin-surface .heading3}

After the TIN surface has been created, a grid layer will be created by
sampling the TIN surface at a regularly spaced interval. Each sample
gives the surface value at a particular grid cell center. If a mask map
is being used, samples will only be taken in areas where the mask map
indicates no clipping.
