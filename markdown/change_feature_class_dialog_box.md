## Change Feature Class Dialog Box {#t131583 .heading2}

Open this dialog box by selecting one or more features from a read-only
or a read-write warehouse, or both, and then by selecting **Vector \>
Feature \> Change** (GeoMedia Professional).  Use this dialog box to
select a new destination feature class from a read-write warehouse.\
 

### Dialog Box Options {#dialog-box-options .heading3}

**Target feature class**

Select the new feature class from the drop-down list, which contains a
list of all the open writable connections, categories and reference
features, and the feature classes in each.  The type of feature classes
listed depends on the type of selected features. If all the selected
features are of same geometry type, then this drop-down lists the
feature classes of that geometry type only. In the case where the select
set contains combination of features from point, line, and area types,
this drop-down lists the feature classes of the compound geometry type
only.

**Copy values from matching attributes**

Select to copy the values of the matching attribute fields and the
geometry to the destination feature class. This option is checked by
default.

**Delete original feature**

Select to delete the original feature.  By default, this option is
checked, meaning that after a **Change Feature Class** workflow, the
originating features from the read-write warehouse are deleted from the
source feature class.  The originating features from the read- only
warehouse will not be deleted.  If this check box is not checked, then
the original features are not deleted after the **Change Feature Class**
process.  This option is disabled when all the selected features are
from a read-only warehouse.\
 \
