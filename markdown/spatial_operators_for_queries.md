## Spatial Operators for Queries {#t131704 .heading2}

The following spatial operators may be used when performing a spatial
query.  In addition, a spatial qualifier may be used in conjunction with
any of the available spatial operators.  If the **Not** qualifier is
checked on the **Spatial Query** dialog box, the qualifier simply
returns the elements from the first/top input feature class or query
that were not found by the selected operator.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The spatial operators used by
**Spatial Query** are different from the Oracle Spatial Cartridge
specific operators used by the **Native Query** command.

![](o131705.png){#f131705 .hgdalloutputslinkedgeomediatemplate
height="141" width="321" vspace="0" hspace="0" align="bottom"
border="0"}

![](o131706.png){#f131706 .hgdalloutputslinkedgeomediatemplate
height="382" width="571" vspace="0" hspace="0" align="bottom"
border="0"}\
![](o131707.png){#f131707 .hgdalloutputslinkedgeomediatemplate
height="177" width="575" vspace="0" hspace="0" align="bottom"
border="0"}

\
![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A point meets a line if it
intersects the line at only one point, and that point is either the
startnode or the endnode of the line. The point does *not* meet the line
if the point intersects the line anywhere besides the startnode or
endnode. The point does *not* meet the line if it intersects both the
startnode and endnode of the line.

\
![](o131708.png){#f131708 .hgdalloutputslinkedgeomediatemplate
height="152" width="573" vspace="0" hspace="0" align="bottom"
border="0"}

\
![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A point overlaps a line if it
intersects the line at any one point other than the start or end node of
the line, if it intersects both the start and end node of the line, or
if it intersects at more than one point.

\
![](o131709.png){#f131709 .hgdalloutputslinkedgeomediatemplate
height="634" width="571" vspace="0" hspace="0" align="bottom"
border="0"}\
![entirelycontainMR1 New](882992.png){#f882992 .embeddedpngfiletemplate
height="535" width="571" vspace="0" hspace="0" align="bottom"
border="0"}\
![](o131711.png){#f131711 .hgdalloutputslinkedgeomediatemplate
height="189" width="573" vspace="0" hspace="0" align="bottom"
border="0"}\
![](o131712.png){#f131712 .hgdalloutputslinkedgeomediatemplate
height="132" width="575" vspace="0" hspace="0" align="bottom"
border="0"}\

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A point touches a line if it meets
or overlaps the line in any way.
