##### Smooth Example {#t367311 .heading5}

### Reduce or Remove Anomalous Values in DEMs {#reduce-or-remove-anomalous-values-in-dems .heading3}

Some Digital Elevation Models
([DEMs](glossary.htm#o368989 "DEM"){#h371718 .jumptemplate
target="_self"}) have extreme artifacts. Artifacts include blocky
segments, banding, and extremely anomalous values. Low-quality source
data and poor seaming typically cause artifacts. Smoothing the DEM
reduces the anomalous artifacts while preserving the overall trends in
elevation variation.

The shaded relief model on the left shows a large number of artifacts
spread across the entire grid layer. These artifacts include blockiness,
banding, and spiky values. The shaded relief model on the right is a
smoothed version of the same DEM.

  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------
  ![](o367991.png){#f367991 .hgdalloutputslinkedgeomediatemplate height="237" width="180" vspace="0" hspace="0" align="bottom" border="0"}   ![](o367992.png){#f367992 .hgdalloutputslinkedgeomediatemplate height="237" width="180" vspace="0" hspace="0" align="bottom" border="0"}
  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------

### Despeckle Noisy or Speckled Remote Sensing Imagery {#despeckle-noisy-or-speckled-remote-sensing-imagery .heading3}

The air photo at left exhibits speckling and noise. The image at right
has been despeckled using the **Smooth** command with the **Unweighted
average** option and a **Window size** width of five cells. Note that
the larger the **Window size** specified in the command dialog settings,
the more smoothed and blurred the image becomes. Larger **Window sizes**
reduce speckles and noise but at the cost of increased image blurring.
Smaller **Window sizes** cause less blurring but do not reduce the
anomalous values quite as well.

  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------
  ![](o367993.png){#f367993 .hgdalloutputslinkedgeomediatemplate height="197" width="230" vspace="0" hspace="0" align="bottom" border="0"}   ![](o367994.png){#f367994 .hgdalloutputslinkedgeomediatemplate height="192" width="230" vspace="0" hspace="0" align="bottom" border="0"}
  ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------

``` preformatted-small
```

### Weighted Averaging of a Continuous Surface {#weighted-averaging-of-a-continuous-surface .heading3}

**Smooth** can be used to apply a **Weighted average** to a continuous
surface. One application of this is to produce shaded relief models of
DEMs (refer to the **[Shaded
Relief](shadedrelief-details.htm "Shaded Relief"){#h367547 .jumptemplate
target="_self"}** command for more detail about producing shaded relief
models). The weights commonly used to create a shaded relief model are
shown at right. These weights are defined in the **Filter kernel** edit
space.

  ------------------------------------------------------------------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------
  ![](o367995.png){#f367995 .hgdalloutputslinkedgeomediatemplate height="238" width="184" vspace="0" hspace="0" align="bottom" border="0"}   ![](o367996.png){#f367996 .hgdalloutputslinkedgeomediatemplate height="81" width="81" vspace="0" hspace="0" align="bottom" border="0"}
  ------------------------------------------------------------------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------

Applying the above weights to the DEM produces the image below. Apparent
illumination is from the upper left and simulates light shining on the
DEM from the northwest.

![](o367997.png){#f367997 .hgdalloutputslinkedgeomediatemplate
height="237" width="184" vspace="0" hspace="0" align="bottom"
border="0"}

``` preformatted-small
```

### Smooth Anomalous Values in Ordinal Data {#smooth-anomalous-values-in-ordinal-data .heading3}

The grid layer \"Ranked Suitability for Agri\" was generated by
combining remote sensing imagery, soil grid layers, drainage grid
layers, and land use grid layers. Due to anomalies in the remote sensing
data, some cells were not ranked and remain as "VOID":

![](o367998.png){#f367998 .hgdalloutputslinkedgeomediatemplate
height="290" width="439" vspace="0" hspace="0" align="bottom"
border="0"}

The **Smooth** command was used to assign values to the VOID cells based
on the median value of the nearest neighbor cells. Note that all
resulting cells have non-VOID values.

![](o367999.png){#f367999 .hgdalloutputslinkedgeomediatemplate
height="287" width="435" vspace="0" hspace="0" align="bottom"
border="0"}

``` preformatted-small
```

### Smooth Anomalous Values in Nominal Data {#smooth-anomalous-values-in-nominal-data .heading3}

Anomalous or missing values in nominal/categorical (for example,
classified satellite data) data can be (re)assigned with the **Smooth**
command. Anomalous values in classified satellite data are often
referred to as [mixels](glossary.htm#o369003 "Mixel"){#h371725
.jumptemplate target="_self"}. It is not appropriate merely to fill
these values with simple averaging, as this will not yield desirable
results. Mixels should be assigned actual values from the data set,
rather than the intermediate values that would result from averaging. To
remove mixel values in nominal data, use the **Unweighted average**
option with the **Median** setting.

The grid layer \"Chatham Classified\" was generated by performing an
unsupervised classification on remote sensing imagery. Some forest cells
within the forest patches were not properly classified and some
non-forest cells were classified as forest. The mixel values appear here
as isolated speckles within patches of the other coverage type:

![](o368000.png){#f368000 .hgdalloutputslinkedgeomediatemplate
height="405" width="440" vspace="0" hspace="0" align="bottom"
border="0"}

Using the **Unweighted average** option with the **Median** setting,
these mixels were reclassified based on the most common value of their
four nearest neighbors.

![](o368001.png){#f368001 .hgdalloutputslinkedgeomediatemplate
height="405" width="440" vspace="0" hspace="0" align="bottom"
border="0"}

[Smooth](smooth-details.htm "Smooth"){#h367546 .jumptemplate
target="_self"}

[Smooth
Troubleshooting](smooth-errors.htm "Smooth Troubleshooting"){#h367990
.jumptemplate target="_self"}
