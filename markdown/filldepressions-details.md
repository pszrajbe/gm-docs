#### Fill Depressions {#t367283 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \> Fill
Depressions.**

The **Fill Depressions** command is designed to optimize Digital
Elevation Models ([DEMs](glossary.htm#o368989 "DEM"){#h370984
.jumptemplate target="_self"}) for use in hydrologic modeling. It
produces a layer representing a smoothed surface, with all depressions
(which could interfere with the modeling of surface run-off) filled in.
Any DEM used as input for the sequence of commands used to identify
drainage networks and watersheds must be depressionless.

**Fill Depressions** should be used with caution, and the results
compared with what is known about the terrain characteristics of the
region being modeled. The results of the operation can differ
significantly from the actual terrain. In some cases, when the primary
use of the results is modeling surface runoff, the differences are
acceptable. However, this is a judgement that must be made based on
local knowledge.

### Inputs {#inputs .heading3}

**Fill Depressions** takes as **Source layer** a grid layer representing
a continuous surface. Most commonly, **Fill Dpressions** is used on
Digital Elevation Models (DEMs).

### Results {#results .heading3}

**Fill Depressions** produces a smoothed, continuous surface **Result
layer**, without pits, ponds, or depressions.

### Details {#details .heading3}

**Fill Depressions** is a multi-pass operation. It begins with an
identification and \"filling\" of single-cell pits, which are typically
data flaws resulting from the interpolation processes that produce the
DEM.

The next step is a flow direction analysis, which identifies anomalous
areas at which flow analysis would be \"stalled.\"

For each anomalous cell, the drainage basin, made up of all cells that
contribute flow into that cell, is identified. These drainage basins are
the depressions that will be filled. The value of each cell in the basin
is compared with the elevation value of the basin outlet. All cells with
value VOID or with values less than that of the outlet are assigned the
value of the outlet; all other cells retain their original values. This
mimics filling the depressions with water to the level where the water
spills out of the depression.

The process is iterated until no anomalous cells are found, and all
depressions are filled.

[Fill Depressions
Example](filldepressions-example.htm "Fill Depressions Example"){#h367894
.jumptemplate target="_self"}
