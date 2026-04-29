##### Insolation Example {#t367301 .heading5}

The **Insolation** command determines the average solar radiation (in
Watts/m^2^) reaching the ground for each cell in a surface layer.
Insolaiton is applicable only to locations on the surface of the Earth.

### What can Isolation be used for? {#what-can-isolation-be-used-for .heading3}

The **Insolation** command can be used for a multitude of applications
involving estimating the solar flux on the ground. Use the
**Insolation** command to:

- Model or monitor vegetative response to seasonal and daily variation
  in insolation.  \
- Compare measured insolation values to a potential optimum by deriving
  a baseline.  \
- Calculate cloud cover and atmospheric attenuation based upon potential
  insolation versus measured insolation.  \
- Perform temporal simulation modelling.  \
- Estimate ground insolation based on non-flat terrain.  \
- Study crop, forestry, and viticulture productivity.  \
- Estimate snowmelt rates.  \
- Model alignment of vinyard trellises  \
- Estimate light limitations on photosynthesis.  \
- Estimate daily insolation for a Solar Radiation Model.  \
- Model lighting conditions during a specific event such as modelling a
  crime scene or reconstructing a photograph.  \
- Calibrate hemispherical photographs in forestry studies.  \
- Calibrate reflected light whole hemisphere satellite imagery.

### Simple Estimate of Isolation with 30% Cloud Cover {#simple-estimate-of-isolation-with-30-cloud-cover .heading3}

For most applications of the **Insolation** command, consider
automation, as it is probable that the command will have to be run
multiple times to derive the results that most analyses will require.
Below is a simplified example of how the command can be used to estimate
average insolation for a particular day. Begin with a Digital Elevation
Model (DEM) of the area of interest.

![](o373619.png){#f373619 .hgdalloutputslinkedgeomediatemplate
height="525" width="397" vspace="0" hspace="0" align="bottom"
border="0"}

Run the **Insolation** command in 15 minute increments from sunrise to
sunset. Insolation after sunset is 0, even though the landscape may be
lit by photons scattered from the atmosphere and high altitude clouds.
Specify the DEM, the data the start time, the time zone, and indicate
whether Daylight Savings is in effect. Assign a unique name to each
layer.

![](o367934.png){#f367934 .hgdalloutputslinkedgeomediatemplate
height="405" width="467" vspace="0" hspace="0" align="bottom"
border="0"}

Below is a selection of 9 layers to show the progress of the 68 15
minute intervals between 0600h and 2100h.

  ------------------------------------------------------------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------
  ![](o373609.png){#f373609 .hgdalloutputslinkedgeomediatemplate height="525" width="397" vspace="0" hspace="0" align="bottom" border="0"}   ![](o373618.png){#f373618 .hgdalloutputslinkedgeomediatemplate height="525" width="397" vspace="0" hspace="0" align="bottom" border="0"}     ![](o373617.png){#f373617 .hgdalloutputslinkedgeomediatemplate height="525" width="397" vspace="0" hspace="0" align="bottom" border="0"}
  0600h                                                                                                                                      0800h                                                                                                                                        1000h
  ![](o373616.png){#f373616 .hgdalloutputslinkedgeomediatemplate height="525" width="397" vspace="0" hspace="0" align="bottom" border="0"}   ![](o373615.png){#f373615 .hgdalloutputslinkedgeomediatemplate height="525" width="397" vspace="0" hspace="0" align="bottom" border="0"}     ![](o373614.png){#f373614 .hgdalloutputslinkedgeomediatemplate height="525" width="397" vspace="0" hspace="0" align="bottom" border="0"}
  1200h                                                                                                                                      1400h                                                                                                                                        1600h
  ![](o373613.png){#f373613 .hgdalloutputslinkedgeomediatemplate height="525" width="397" vspace="0" hspace="0" align="bottom" border="0"}   ![](o373609.png){#f373609_1 .hgdalloutputslinkedgeomediatemplate height="525" width="397" vspace="0" hspace="0" align="bottom" border="0"}   ![](o373611.png){#f373611 .hgdalloutputslinkedgeomediatemplate height="525" width="397" vspace="0" hspace="0" align="bottom" border="0"}
  1800h                                                                                                                                      2000h                                                                                                                                        2100h
  ------------------------------------------------------------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------

Once the 61 layers have been created, use the calculator to determine
average (AVG function), maximum (MAX function), minimum (MIN function)
insolation value for each cell:

+--------------------------------------+--------------------------------------+
|                                      | ![](o367945.png){#f367945            |
|                                      | .hgdalloutputslinkedgeomediatemplate |
|                                      | height="467" width="361" vspace="0"  |
|                                      | hspace="0" align="bottom"            |
|                                      | border="0"}                          |
|                                      |                                      |
|                                      |                                      |
|                                      |                                      |
| ![](o373610.png){#f373610            |                                      |
| .hgdalloutputslinkedgeomediatemplate |                                      |
| height="525" width="397" vspace="0"  |                                      |
| hspace="0" align="bottom"            |                                      |
| border="0"}                          |                                      |
+--------------------------------------+--------------------------------------+

Many other such analyses can be done. For example an integration
function could be written in VB to calculate the total insolation for
every cell given the points on a curve that can be generated at regular
intervals.

[Insolation](insolation-details.htm "Insolation"){#h367946 .jumptemplate
target="_self"}

####  {#section .heading4}
