##### Geometry Tests {#t341708 .heading5}

The following geometry tests are performed during Create Conflation
Links.

[Line-to-Line](349314.htm "Line-to_Line"){#h349320 .jumptemplate
target="_self"}

[Area-to-Area](349315.htm "Area-to-Area Test"){#h349321 .jumptemplate
target="_self"}

[Point-to-Point](349316.htm "Point-to-Point Test"){#h349322
.jumptemplate target="_self"}

[Area-to-Line](349317.htm "Area-to-Line Test"){#h349323 .jumptemplate
target="_self"}

[Area-to-Point](349318.htm "Area-to-Point Test"){#h349324 .jumptemplate
target="_self"}

[Line-to-Point](349319.htm "Line-to-Point Test"){#h349325 .jumptemplate
target="_self"}

The geometry tests involving different geometry types (area, line, and
point) are performed regardless of which connection contains which
feature type.  For example, the area-to-line geometry test is the same
whether the area feature class is in Connection 1 or Connection 2.

Text features are treated as points.  For example, when an area feature
type is compared to a text feature type, the Area-to-Point geometry test
is applied.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The text origin is used as the
location of the text feature.
