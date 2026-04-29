##### Shaded Relief {#t367351 .heading5}

The **Shaded Relief** command creates a shaded relief model from a
continuous surface grid layer such as a Digital Elevation Model (DEM).
 Shaded relief models can provide dramatic views of surface features and
are used primarily for visualization and communication.  The method of
shading in the **Shaded Relief** command employs a Low-Pass filter with
a user-defined azimuth of illumination.

![](o368121.png){#f368121 .hgdalloutputslinkedgeomediatemplate
height="202" width="522" vspace="0" hspace="0" align="bottom"
border="0"}

See the following topic for more information:

[Shaded Relief](shadedrelief-details.htm "Shaded Relief"){#h367547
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

Now when you display the shaded result layer in the GeoMedia map window,
the software will know that a Spline interpolation needs to be done and
where in the process chain to run the Spline interpolation.

**Options**

**Sun direction**

Select one of the eight cardinal direction for the sun\'s position.
 This value sets the apparent position of the bright light providing the
\"shade\" of the shaded relief view.

**Shade result type**

Select the type of artifact to display.  The **Shaded areas** option
generates a hillshading effect (only areas of shade are painted with
gray tones).  The **Illuminated areas** option generates an output layer
where only areas of illumination are painted with gray tones.  The **All
areas** option applies a shaded relief effect to the layer in which both
illuminated and shaded areas are shaded from black to white.

**Smoothing factor**

Select the level of blurring.  The higher the degree of blurring, the
larger the averaging kernel (1 = 3x3 cells, 2 = 5x5 cells, 3 = 7x7
cells, 4 = 9x9 cells, 5 = 11x11 cells, etc.) and hence the greater the
blurring generalization that takes place. The smoothing factor must be
set to an integer value from one to ten.  See the following example of
different smoothing factors.

![](o368122.png){#f368122 .hgdalloutputslinkedgeomediatemplate
height="145" width="537" vspace="0" hspace="0" align="bottom"
border="0"}

**Result layer name**

Type a name for the output layer or accept the default name of **Shaded
Relief Result Layer**.
