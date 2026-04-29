## Default Feature Class Geometry Properties {#t132512 .heading2}

When you add a [feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
to a [legend](javascript:toggleInline('130797') "legend"){#h130797
.expandinginlinetemplate target="_self"}[ The interactive control center
that determines what is displayed in the map window. Through the legend,
you control which map objects are displayed in the map window and how
they look.]{#d130797 .expandinginline style="display:none"} , the
software must determine how to display the
[feature](javascript:toggleInline('130859') "feature"){#h130859
.expandinginlinetemplate target="_self"}[ A geographic entity that is
represented on a map by geometry and defined by nongraphic attributes in
the database. A single instance of a feature within a feature
class.]{#d130859 .expandinginline style="display:none"}
[geometry](javascript:toggleInline('130938') "geometry"){#h130938
.expandinginlinetemplate target="_self"}[ The graphic representation of
a feature in the map window. Features are represented by five geometry
types: area, linear, point, compound, and graphics (labels).]{#d130938
.expandinginline style="display:none"} in the map window. For example,
if you add a road, the road will have a line weight, color, and so on.

If an entry for the feature class has been added to the [master
legend](javascript:toggleInline('132513') "master legend"){#h132513
.expandinginlinetemplate target="_self"}[ Controls the default
legend-entry properties for feature classes. The master legend serves as
a template for feature classes across all legends in a
GeoWorkspace.]{#d132513 .expandinginline style="display:none"} , the
feature will appear with the
[properties](javascript:toggleInline('132515') "legend properties"){#h132515
.expandinginlinetemplate target="_self"}[ The display characteristics of
map objects and of the legend itself. Legend properties dictate how an
object looks in the map window and how the associated entry appears on
the legend.]{#d132515 .expandinginline style="display:none"} defined for
the master legend entry. If a master legend entry has not been added,
the software displays the feature using default properties and creates
an entry in the master legend.

The following is a list of the default properties that the software uses
if a master legend entry has not been added.

  ------------------- -------------------------------------------------------------------
  Property            Default
                       
  **Title:**          \<FeatureClassName\>
                       
  **Subtitle:**       None
                       
  **Display mode:**   On
                       
  **Locatability:**   On
                       
  **Visibility:**     On
                       
  **Style:**          The software uses default point, line, and area style properties.
  ------------------- -------------------------------------------------------------------

 \
![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- For additional fields, the default title will be \<Field Name\> of
  \<Feature class name\>.
- Legend entries on additional fields will be added to the master legend
  but will not be accessible through the application GUI.
