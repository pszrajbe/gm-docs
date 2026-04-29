##### Random Sample Example {#t367222 .heading5}

The **Random Sample** command extracts the specified number of data
points from any grid layer. As a result, this command is very useful in
thinning out data for
[interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"}.

### Preparing Data For Use With the Interpolation Commands {#preparing-data-for-use-with-the-interpolation-commands .heading3}

The **[Ordinary
Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453
.jumptemplate target="_self"}** command is restricted in that it can
only efficiently interpolate 500 data points. Use **Random Sample** to
reduce to 500 the number of sample points for an **Ordinary Kriging**
**Source layer**. The fewer the number of input points, the faster
Ordinary Kriging executes and the smoother the results will be.

The **[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}** command often produces better results when the input
contours are sampled to reduce density. Use **Random Sample** to reduce
the number of sample points for a **Spline** **Source layer**.

[Random Sample](random-details.htm "Random Sample"){#h367554
.jumptemplate target="_self"}

[Random Sample
Troubleshooting](random-errors.htm "Random Sample Troubleshooting"){#h367784
.jumptemplate target="_self"}

#####  {#section .heading5}

####  {#section-1 .heading4}
