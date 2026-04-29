##### Display in Map Window Examples {#t367397 .heading5}

### Workflow for Displaying a Grid Analysis Layer that has Greater than 256 Zones {#workflow-for-displaying-a-grid-analysis-layer-that-has-greater-than-256-zones .heading3}

1.  On the **Grid** tab, in the **Layer** panel, click **View Legend.**

2.  Use the Name drop down list in the View Legend(s) dialog to specify
    the Grid Layer that you want to format and in turn display in the
    GeoMedia Legend.

3.  Use the legend formatting facilities to format the legend to desired
    settings.

    In the example below, the source layer's legend is a default legend
    with the exception that a different color ramp has been applied
    (light blue through yellow to dark red).

    ![](o368277.png){#f368277 .hgdalloutputslinkedgeomediatemplate
    height="476" width="369" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Click **Apply** to save these formatting changes.

5.  Click **Close** to close the **View Legend(s)** dialog.

6.  Invoke the **Display** command.

7.  When the **Display** dialog appears, select the appropriate Grid
    layer.

    ![](o368278.png){#f368278 .hgdalloutputslinkedgeomediatemplate
    height="241" width="288" vspace="0" hspace="0" align="bottom"
    border="0"}

8.  The specified Grid Analysis layer will be added to the active
    GeoMedia map window and a new entry(ies) is added to the GeoMedia
    Legend. In this instance the 256 limit is exceeded and therefore the
    Image feature class legend entry will not include any sub-entries.

    ![](o368279.png){#f368279 .hgdalloutputslinkedgeomediatemplate
    height="407" width="660" vspace="0" hspace="0" align="bottom"
    border="0"}

### Workflow for Displaying a Grid Analysis Layer that has Less than 256 Zones {#workflow-for-displaying-a-grid-analysis-layer-that-has-less-than-256-zones .heading3}

1.  On the **Grid** tab, in the **Layer** panel, click **View Legend.**.

2.  Use the Name drop down list in the View Legend(s) dialog to specify
    the Grid Layer that you want to format and in turn display in the
    GeoMedia map window.

3.  Use the legend formatting facilities to format the legend to desired
    settings.

    In the example below, the source layer's legend has been formatted
    to contain 11 zones, colored using a red through light blue color
    ramp, elevation ranges formatted to reflect feet, and the percent
    element has been formatted to percentages.

    ![](o368280.png){#f368280 .hgdalloutputslinkedgeomediatemplate
    height="476" width="369" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Click **Apply** to save these formatting changes.

5.  Click **Close** to close the View Legend(s) dialog.

6.  Invoke the **Display** command.

7.  When the **Display** dialog appears, select the appropriate Grid
    layer.

    ![](o368281.png){#f368281 .hgdalloutputslinkedgeomediatemplate
    height="241" width="288" vspace="0" hspace="0" align="bottom"
    border="0"}

8.  The specified Grid Analysis layer will be added to the active
    GeoMedia map window and a new thematic entry is added to the
    GeoMedia Legend. In this instance, the 256 limit is not exceeded and
    therefore the Image feature class will include sub-entries that
    reflect the contents and format of the source Grid Analysis layer.

    ![](o368282.png){#f368282 .hgdalloutputslinkedgeomediatemplate
    height="402" width="656" vspace="0" hspace="0" align="bottom"
    border="0"}
