##### Buffer Example {#t367378 .heading5}

### Measuring Distance From a Point (Creating a Buffer) {#measuring-distance-from-a-point-creating-a-buffer .heading3}

Buffer zones are regions that surround a location or set of locations
and are measured to a specific distance. For example, the buffer zone
for a fire hydrant might be the maximum length of a fire hose. To make
sure there is sufficient coverage for fire fighting, the **Buffer**
command could be used to generate buffer zones around every fire hydrant
in a city to find areas that are not adequately protected.

Buffers can also be used to create an area for statistical calculation.
For example, a buffer might be used to determine how many towns fall
within a certain radius of a city. This is done by first measuring a
radial distance from the city. This radial distance is a buffer. Use the
**[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command to assign a single value to the buffer, then
use the **[Zonal Score](zonalscore-details.htm "Zonal Score"){#h367799
.jumptemplate target="_self"}** command to calculate the number of towns
on a town layer that fall within the buffer zone.

### Measuring Distance From a Line (Creating a Buffer) {#measuring-distance-from-a-line-creating-a-buffer .heading3}

Buffer zones are regions that surround a location or set of locations
and are measured to a specific distance. For example, a commercial
developer may want to build within one kilometer of a highway. A buffer
zone for a road network is measured out to one kilometer from the
highway.

The highway map is specified by the **Source layer** option. Each
highway cell has a non-VOID value and each non-highway cell has the
value VOID. The highway cells could be univalued or each segment of
highway could have a unique value to take advantage of the **Source
value** result option.

There are many ways that a one kilometer buffer can be specified in the
**Maximum distance** text field: for example, 1 kilometer, 1.0
kilometer, 1000 meters, or 1000.0 meters can be specified. A **Maximum
distance** of one kilometer returns distance values rounded up to the
nearest kilometer. A **Maximum distance** of 1000 meters returns
distance values rounded up to the nearest one meter. A **Maximum
distance** of 1.0 kilometer returns distance values rounded up to the
nearest one-tenth of a kilometer. A **Maximum distance** of 1000.0
meters returns distance values rounded up to the nearest one-tenth of a
meter.

[Buffer](buffer-details.htm "Buffer"){#h367581 .jumptemplate
target="_self"}
