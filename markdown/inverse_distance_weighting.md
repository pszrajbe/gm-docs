##### Inverse Distance Weighting {#t367348 .heading5}

The **Inverse Distance Weighting** (IDW) command is an interpolation
function that uses an Inverse Distance Weighting algorithm to create a
continuous data set from data that is incomplete.  It computes values
for VOID cells based on the values of neighboring non-VOID cells.

![](o368115.png){#f368115 .hgdalloutputslinkedgeomediatemplate
height="224" width="566" vspace="0" hspace="0" align="bottom"
border="0"}

![](o368116.png){#f368116 .hgdalloutputslinkedgeomediatemplate
height="237" width="660" vspace="0" hspace="0" align="bottom"
border="0"}

See the following topics for more information:

[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"}

[Interpolation](interpolation_explained.htm "Interpolation"){#h368117
.jumptemplate target="_self"}

### Details {#details .heading3}

**Source layer name**

Specify the source layer and where in the process chain the new layer
should be placed.  For example, if you needed to fill in some large gaps
by running a Spline interpolation and wanted to insert that step into
the process chain, you would do the following:

Given the process chain:

1.  Source Elevation Data
2.  Inverse Distance Weighting
3.  Smooth result layer
4.  Shaded result layer

You would open the **Spline** dialog box, select **Inverse Distance
Weighting** as the source layer, provide processing parameters, and
click **OK**.  The "Smooth result layer" would update its source to
point to the new Spline layer, and the Spline layer would update its
source to point to "Inverse Distance Weighting."  The resulting process
chain would look like this:

1.  Source Elevation Data
2.  Inverse Distance Weighting
3.  Spline
4.  Smooth result layer
5.  Shaded result layer

Now when you display the Shaded result layer in the GeoMedia map window,
the software will know that a Spline interpolation needs to be done and
where in the process chain to run the Spline interpolation.

**Options**

**First pass grid spacing**

Specify a first pass grid spacing of 2 to 10 to increase the speed of
the interpolation. The higher the spacing number, the faster the
process; however, increasing the spacing value reduces accuracy.

**Search radius**

Defines the interpolation neighborhood. The larger this value, the
longer the processing time.  This value must be a number greater than
zero.

**Weighting method**

Two Weighting methods are available for calculating unknown values based
on known values: **Inverse** and **Inverse Squared**. Each neighboring
non-VOID cell contributes to the interpolated value of the target cell
based on its distance from the target cell. Closer cells contribute more
than cells farther away. When the **Inverse** option is selected, the
weighting is based on the distance from the target cell. If the
**Inverse Squared** option is selected, the weighting is based on the
square of the distance from the target, further reducing the influence
of more distant cells.

**Result layer name**

Type a name for the output layer or accept the default name of **Inverse
Distance Weighting Result Layer**.
