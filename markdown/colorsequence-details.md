###### Applying Color Sequences {#t367395 .heading6}

### Overview {#overview .heading3}

Color sequences are applied to
[zones](glossary.htm#o368999 "Zone"){#h369018 .jumptemplate
target="_self"} via a grid layer\'s [Legend
window](legendwindow-details.htm "Legend Window"){#h367602 .jumptemplate
target="_self"}.

A color sequence is a gradation of color that begins at a specified
point in color space and ends at another specified point in color space.
A sequence can move from black to white, from dark blue to light blue,
from red to green, and so on. Sequences can be applied to all the zones
in the legend or to a selected subset of legend zones.

Color sequences can show a gradation from few to many, from one type of
phenomenon to another, or can visually group related phenomena.

### Applying a Color Sequence to Legend Entries {#applying-a-color-sequence-to-legend-entries .heading3}

1.  Select the legend entries by clicking on the first entry of interest
    and dragging to the last entry of interest, or by using the Shift
    key with the left mouse button to highlight multiple legend entries.
2.  Right-click the mouse inside the [Legend
    window](legendwindow-details.htm "Legend Window"){#h367602_2
    .jumptemplate target="_self"} to activate the legend context menu.
3.  Choose the **Color Sequence** option to activate the Color Sequence
    dialog box (shown below).
4.  Select the desired start and end colors for the sequence using the
    color selection buttons at each end of the color sequence bar. This
    sets the start and end points of the sequence within color space.
5.  Select the **Path type** that the sequence will follow through color
    space. See below for an explanation of the various Path types.
6.  Specify the method for allocating the colors among the selected
    legend entries using the **Distribution** drop-down list. See below
    for an explanation of the Distribution types

![](o368265.png){#f368265 .hgdalloutputslinkedgeomediatemplate
height="127" width="387" vspace="0" hspace="0" align="bottom"
border="0"}

#### Path Types Through Color Space Between the Start and End Points {#path-types-through-color-space-between-the-start-and-end-points .heading4}

  ---------------------------------------------------------------------------------------------------------------------------------------- ----------------------
  ![](o368266.png){#f368266 .hgdalloutputslinkedgeomediatemplate height="22" width="18" vspace="0" hspace="0" align="bottom" border="0"}   Clockwise arc
  ![](o368267.png){#f368267 .hgdalloutputslinkedgeomediatemplate height="22" width="20" vspace="0" hspace="0" align="bottom" border="0"}   Counterclockwise arc
  ![](o368268.png){#f368268 .hgdalloutputslinkedgeomediatemplate height="22" width="22" vspace="0" hspace="0" align="bottom" border="0"}   Straight line
  ---------------------------------------------------------------------------------------------------------------------------------------- ----------------------

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The same start and end points can
be used to specify quite different color sequences.

#### Distribution Types {#distribution-types .heading4}

There are three ways to apply a color sequence to selected legend
entries. These options determine how the line through color space will
be divided:

- **Sequential** assigns colors to legend entries at equally-spaced
  intervals along the color path.
- **Change in zone value** assigns colors along the color path at
  intervals determined by the relative change in value from one zone to
  the next.
- **Change in zone area** assigns colors along the color path at
  intervals determined by the relative change in area from one zone to
  the next
