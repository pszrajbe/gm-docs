##### Blending Examples {#t367357 .heading5}

The **Blending** command is used to create a blended view that combines
all the visual features and information from the layers that contribute
to it. A blended views can place the results of a spatial analysis in
context, and communicate these results in a meaningful way.

### Showing the results of a viewshed analysis {#showing-the-results-of-a-viewshed-analysis .heading3}

In this example, a blended view is created to show the results of a
viewshed analysis. The
**[Viewshed](viewshed-details.htm "Viewshed"){#h367580 .jumptemplate
target="_self"}** command is applied to a DEM to identify the areas
visible from two viewpoints on scenic highways (shown in the map below
as large, black dots).

![](o368176.png){#f368176 .hgdalloutputslinkedgeomediatemplate
height="312" width="396" vspace="0" hspace="0" align="bottom"
border="0"}

The resulting grid layer shows the areas visible from each viewpoint.
The areas visible from one viewpoint are black; the areas visible from
the other viewpoint are gray.

![](o368177.png){#f368177 .hgdalloutputslinkedgeomediatemplate
height="256" width="339" vspace="0" hspace="0" align="bottom"
border="0"}

The **Blending** command can be used to visually combine the viewshed
results with the DEM layer:

![](o368178.png){#f368178 .hgdalloutputslinkedgeomediatemplate
height="259" width="342" vspace="0" hspace="0" align="bottom"
border="0"}

and a shaded relief image:

![](o368179.png){#f368179 .hgdalloutputslinkedgeomediatemplate
height="252" width="342" vspace="0" hspace="0" align="bottom"
border="0"}

to create a blended view that communicates those results effectively.

The three layers are added to the **Blending** **Layers** list, with the
stacking order, from the top down: Viewshed, Shaded Relief, DEM.

Initially, the view shows only the viewshed superimposed on the shaded
relief.

![](o368180.png){#f368180 .hgdalloutputslinkedgeomediatemplate
height="258" width="341" vspace="0" hspace="0" align="bottom"
border="0"}

The Blending tools can be used to edit and combine the information in
all three layers.

First, the **Legend** tab for the viewshed layer is used to group the
two viewshed zones together, with both appearing as black. The viewshed
layer is assigned the Blend (average) Blending mode, and is set to 80%
Opacity.

![](o368181.png){#f368181 .hgdalloutputslinkedgeomediatemplate
height="257" width="339" vspace="0" hspace="0" align="bottom"
border="0"}

Next, the shaded relief layer is given the default **Blending mode**
(Normal (cover)), an **Opacity** setting of 50%, and a **Contrast**
setting of 50.

![](o368182.png){#f368182 .hgdalloutputslinkedgeomediatemplate
height="258" width="339" vspace="0" hspace="0" align="bottom"
border="0"}

The resulting blended view shows the viewsheds in the context of terrain
and elevation information. The blended view can be flattened and saved
as a grid layer, which can be used for visualization and communication.
The blending parameters can also be saved, as a blending configuration
file (.gbc file). The blending configuration file can be loaded in the
**Blending** window to replicate the layer list, stacking order, and
visual parameters used to create the view.

[Blending](blending-details.htm "Blending"){#h368183 .jumptemplate
target="_self"}
