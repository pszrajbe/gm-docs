##### Isoline Examples {#t367304 .heading5}

The **Isolines** command analyzes a grid layer of continuous data and
creates a linear feature class with an attribute named \"IsolineValue.\"
The attribute value is the Z or data value associated with each isoline.
A map of isolines is called an isopleth map. Isopleth maps are used to
generalize and simplify maps of continuous data. Contour maps, in which
the isolines are lines of constant elevation, are probably the most
common example of isopleth maps. Other examples are isopleth maps
showing pollutant concentration, mineral deposition, rock unit
thickness, gravitational acceleration, atmospheric pressure, air or
water temperature, crime incident frequency, salinity, or
evapotranspiration.

This help topic contains five Isoline Generation examples.

[Using Isolines to Create
Contours](isoline-examples.htm#o371669 "Using Isolines to Create Contours"){#h371713
.jumptemplate target="_self"}

[Using Line Generalization Parameters to Generalize
Contours](isoline-examples.htm#o371670 "Using Line Generalization Parameters to Generalize Contours"){#h371714
.jumptemplate target="_self"}

[Using Smoothing Parameter to Smooth
Contours](isoline-examples.htm#o371671 "Using Smoothing Parameter to Smooth Contours"){#h371715
.jumptemplate target="_self"}

[Using the Calculator and Smooth Commands to Preprocess DEM and Yield
Smoother
Contours](isoline-examples.htm#o371672 "Using the Calculator and Smooth Commands to Preprocess DEM and Yield Smoother Contours"){#h371716
.jumptemplate target="_self"}

[Using Labeling Parameters to Create Contour
Labels](isoline-examples.htm#o371673 "Using Labeling Parameters to Create Contour Labels"){#h371717
.jumptemplate target="_self"}

[]{#o371669}

###### Using Isolines to Create Contours {#t371669 .heading6}

The **Isolines** command is designed to produce isolines for continuous
data sets. The default parameters in most cases will produce excellent
isolines as long as the original data is of good quality. Examples of
poor quality data include continuous data sets interpolated from
contours, older USGS DEMs, fixed-point integer data, and surface layers
with low cell resolution relative to the requested contour interval.

In this example, a 10m DEM with floating point values is used to
demonstrate the use of the **Isoline** command. Below is a [shaded
relief](shadedrelief-details.htm "Shaded Relief"){#h367547 .jumptemplate
target="_self"} layer generated from the DEM which will be used to
generate the isolines.

![](o367963.png){#f367963 .hgdalloutputslinkedgeomediatemplate
height="299" width="304" vspace="0" hspace="0" align="bottom"
border="0"}

The **Isoline** command is called and the following parameters are
entered. The **Start value** is reset to 0 so that the intervals will be
calculated relative to 0; the **End value** is left at the calculated
default; the **Minimum area** is left at the default of 0, meaning that
all contours regardless of the size of the area being encompassed will
be generated (you may wish to set a minimum area to avoid single cell
isoline polylines); the **Major interval value** is set to 100, meaning
that all isolines which are even multiples of 100, starting at 0, will
be drawn as thick lines; the **Minors between majors** count is set to 4
meaning that between every 100m isoline, there will be 4 minor isolines,
resulting in an isoline interval of 20m; **Line generalizing** and
**Smoothing** are both set to 0. The isoline is given a logical name to
indicate the major and minor intervals.

![](o367964.png){#f367964 .hgdalloutputslinkedgeomediatemplate
height="256" width="360" vspace="0" hspace="0" align="bottom"
border="0"}

This image shows the resulting isolines overlain on the shaded relief
layer.

![](o367965.png){#f367965 .hgdalloutputslinkedgeomediatemplate
height="299" width="304" vspace="0" hspace="0" align="bottom"
border="0"}

This image shows a zoomed-in view of the isolines overlying the shaded
relief layer. The isolines are a feature class with the major isolines
(100m isolines in this example) being thicker than the minor isolines.

![](o367966.png){#f367966 .hgdalloutputslinkedgeomediatemplate
height="299" width="304" vspace="0" hspace="0" align="bottom"
border="0"}

[]{#o371670}

###### Using Line Generalization Parameters to Generalize Contours {#t371670 .heading6}

In the example above, isolines were generated for terrain with a high
degree of topographic variability from good quality floating point data.
In these situations, the isoline algorithm produces excellent results.
In the next example, a lower quality integer (fixed point) DEM will be
used. This DEM represents an area with very little topographic
variability (i.e., relatively flat terrain). First the **Isoline**
command will be run without **Line generalizing** or **Smoothing**.

![](o367967.png){#f367967 .hgdalloutputslinkedgeomediatemplate
height="255" width="358" vspace="0" hspace="0" align="bottom"
border="0"}

The figure below depicts a single closed contour in a generally flat
area. Without line generalizing or smoothing, this line appears jagged.

![](o367968.png){#f367968 .hgdalloutputslinkedgeomediatemplate
height="400" width="420" vspace="0" hspace="0" align="bottom"
border="0"}

To improve results like these, try adding some line generalizing. When
line generalization is used, points are \"removed\" when they fall
outside the **Line generalizing distance** according to the rules of the
Lang Simplification Algorithm.

In the Lang Simplification algorithm, two tolerance values are set by
the user: Number of points (n) to look ahead (**Line generalizing**
parameter), and the Distance tolerance (**Line generalizing distance**
parameter), which is the offset from a line drawn between the first
point and point n+1 away. First the algorithm will construct a vector
between the first point and point n+1 away. Next, it determines the
perpendicular offsets between the intervening points (from point 2 to
point n away) and the vector. Then it determines if any of the offsets
exceed the distance tolerance. If none exceed the distance tolerance,
remove points 2 through n away, otherwise, draw a vector between point 1
and point n away. Determine the perpendicular offsets between points 2
and n-1 away and the new vector. Determine if any of the offsets exceed
the distance tolerance and so on. This process is repeated until either
no points can be removed or all points between point 1 and the point
being tested can be removed.

In the example below, a line generalization of 3 is used with a line
generalization distance of 0.5.

![](o367969.png){#f367969 .hgdalloutputslinkedgeomediatemplate
height="254" width="359" vspace="0" hspace="0" align="bottom"
border="0"}

The results yield a smoother looking isoline with most of the
high-frequency jaggedness removed. The black isoline has undergone point
removal; the white line is the original isoline.

![](o367970.png){#f367970 .hgdalloutputslinkedgeomediatemplate
height="400" width="420" vspace="0" hspace="0" align="bottom"
border="0"}

[]{#o371671}

###### Using Smoothing Parameter to Smooth Contours {#t371671 .heading6}

Now try applying smoothing to see how the original results can be
improved. **Line generalizing** has been turned off and a **Smoothing**
level of 2 is applied. This means that the positions of the points along
the isoline will be moved according to the McMaster Slide Averaging
Algorithm.

Specify the number of points on either side of the point to be moved.
These will be used in the calculation of the smoothed point position
(**Smoothing** parameter). If 2 is selected, then a sliding average
window of 2 points on either side of the point to be smoothed is
positioned over the line segment, centered over point 3, since at least
2 points on either side are required for the calculation. The algorithm
will then calculate the average of the x coordinates and the average of
the y coordinates for the 5 points (number of points = n\*2+1). It will
then draw a vector between the point to be smooth and the average point
of the sliding window, and then determine the mid-point of the vector.
That point becomes the location of the new point. This process is
repeated until all points have been smoothed, moving the sliding window
along the line one point at a time.

In the example below, the first two and the last two points on the line
will not be moved.

![](o367971.png){#f367971 .hgdalloutputslinkedgeomediatemplate
height="255" width="359" vspace="0" hspace="0" align="bottom"
border="0"}

The results yield a smoother isoline, which, while not entirely faithful
to cell centers containing exact matches, produces a line that is much
more in keeping with the expected morphology of an isoline. The white
line is the original non-smoothed isoline and the black line is the
smoothed isoline.

![](o367972.png){#f367972 .hgdalloutputslinkedgeomediatemplate
height="400" width="420" vspace="0" hspace="0" align="bottom"
border="0"}

**Line generalization** produces simpler isolines, made up of longer
line segments, and with fewer vertices. **Smoothing** does not reduce
the complexity of the isoline, but results in a less jagged appearance.
In many cases a combination of **Line generalizing** and **Smoothing**
will produce the most usable results. Often, experimentation is best way
to find the optimal combination for a given data set and application.

[]{#o371672}

###### Using the Calculator and Smooth Commands to Preprocess DEM and Yield Smoother Contours {#t371672 .heading6}

In the example provided above, the line generalization and line
smoothing options are used to create smoother contours. However, this
approach may not always yield the desired results. If this is the case,
try smoothing the source data (i.e. use **Calculator** command to float
the DEM data; then use the **Smooth** command to smooth the **DEM**
command before running the **Isolines** command). This approach can
yield excellent results.

For example, the contours depicted below were generated using RAW
unprocessed elevation data as input (that is, the data values were fixed
integers and the surface had not been smoothed).

![](o367973.png){#f367973 .hgdalloutputslinkedgeomediatemplate
height="333" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

Notice how some contour lines look jagged in some areas. These jags can
detract from the overall appearance of a hardcopy map.

Converting fixed-point integer data to floating-point data and applying
surface smoothing will remove small anomalies, and can result in
smoother contours. Below is an example set of contours illustrating the
results of a contour generation on a smoothed elevation data source.

In this example, smoothing was done using a window size of 5 cells. This
level of smoothing was sufficient to effectively illustrate the
differences between smoothed and RAW data sources.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The higher the level of smoothing
(i.e. the larger the Smoothing window size), the longer the smoothing
process will take.

![](o367974.png){#f367974 .hgdalloutputslinkedgeomediatemplate
height="324" width="425" vspace="0" hspace="0" align="bottom"
border="0"}

When these two results are compared in context of one another, the
differences become apparent. Below is an example set of contours. The
black contours were generated on a RAW elevation source, while the light
gray contours were generated on a smoothed elevation source.

![](o367975.png){#f367975 .hgdalloutputslinkedgeomediatemplate
height="314" width="414" vspace="0" hspace="0" align="bottom"
border="0"}

A higher level of smoothing can be used, but it is not recommended, as
smoothing an elevation source too much can also have adverse affects on
the contours, as contours can become too smooth or too generalized.

[]{#o371673}

###### Using Labeling Parameters to Create Contour Labels {#t371673 .heading6}

1.  Invoke the command.
2.  Select a map from the active Study Area list.
3.  Select the start value, end value, the number of minor isolines
    between the major isolines, etc., from the Generation tab.
4.  Select the Labeling tab to enter the details of the isoline labels.
5.  Select the Isoline labeling details check box to enable all the
    controls in the Isoline labeling details group box.
6.  Select the Isoline labeling details, such as Precision, Orientation,
    Minimum isoline length, a spacing option, Font, and Display frame.
7.  In the Result feature field, type a name for the feature class in
    which the labels will be stored.
8.  (Optional)  If you want the labels to display in the active map
    window, select Place results in map window.
9.  Click **OK** to execute the command. The command will cycle through
    the recordset, which is generated for the details provided in the
    isoline generation tab.  The resulting isolines will be stored in
    the feature class provided in the Result feature field on the
    Generation tab.
10. Next the command will cycle through each record set of the Isoline
    feature class and label every isoline with its Z value, based upon
    the specified Isoline labeling details. Resulting labels will be
    stored in the feature class provided in the Result feature field on
    the Labeling tab.
11. The Grid Analysis progress bar will update accordingly.

[Isolines](isolinegeneration-details.htm "Isolines"){#h367560
.jumptemplate target="_self"}
