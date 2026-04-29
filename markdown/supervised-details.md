#### Supervised {#t367087 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Classification
\> Supervised.**

The **Supervised** command performs a supervised classification on
multispectral, or other multivariate, data. Using a **Training map
layer** that identifies homogenous, representative samples of classes,
the command applies a maximum-likelihood algorithm to the data of one to
five **Source layers**. The product is a **Result layer** in which each
cell has been classified, based on its similarity to the class it most
closely resembles digitally.

### Inputs {#inputs .heading3}

At least one, and up to five, Source layers must be specified. The
Source layers are most often multi-spectral remote sensing images, but
can be any other data set that can be classified based on the maximum
likelihood of class membership, such as petrographic thin sections or
multi-variable statistics.

Multispectral layers are typically obtained from remote sensing data.
[Landsat](glossary.htm#o368997 "Landsat Mission"){#h370585 .jumptemplate
target="_self"} Thematic Mapper images, for example, are available in
seven spectral bands. Multispectral satellite imagery can be used to
derive thematic layers, perform change detection, and prepare maps for
base mapping, planning, land use, resource management, geology,
hydrology and geomorphology.

A **Training map layer** must also be specified. The **Training map**
contains uniquely-encoded cells or groups of cells identifying
representative areas of each class in the Study Area. Ideally, the
training areas should include a full range of the spectral (or other
multi-variate) values that are typical of the classes being identified.

The user must determine in advance what classes exist in the area under
study. This is done using reliable ancillary sources, including ground
truthing, air photos, high-resolution imagery, existing maps, or field
surveys.

A **Training map layer** may be created from a digital air photo,
topographic map, or other image. Using the drawing tools, carefully
create solid polygons or mark areas of cells that represent the classes
that have been defined, and assign each a separate value. A given class
may be defined with more than one training area.

After marking the training areas for each class, use the
**[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command to extract the training sites from the
surrounding cells. All cells outside the training areas must be assigned
the value \"VOID.\" Use the resulting layer as the **Training map
layer**.

The training areas of the **Training map** must not overlap \"VOID\"
cells in the **Source layers** because the maximum-likelihood algorithm
cannot evaluate VOID cells. The **Training map** and **Source layers**
must all have at least one cell in common.

### Results {#results .heading3}

In the **Result layer**, cell values reflect the classes defined by the
**Training map**. If one or more of the Source layers contains cells
with the value \"VOID,\" \"VOID\" will be assigned to the corresponding
cells of the **Result layer**.

[Supervised
Example](supervised-example.htm "Supervised Example"){#h367508
.jumptemplate target="_self"}
