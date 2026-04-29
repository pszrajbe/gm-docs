#### Manage Conflation Rules {#t341696 .heading4}

Conflation involves the execution of various rules that determine how
conflation will be accomplished. In order to conflate date, you must
define rules to indicate linking tolerances and feature class matching.
The rules are stored in a GeoMedia warehouse connection and are used by
**Create Conflation Links** and **Conflate Data**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you created conflation rules
with a non-integer (not a short, integer, or Long data type) primary key
from **Connection 1** or **Connection 2** on the **Feature Class Match**
dialog before GeoMedia Fusion version 6.1.2, the rules are no longer
valid. The **Manage Conflation Rules** and **the Create Conflation
Links** dialogs will not display that rule.

## Workflow {#workflow .heading2}

The general workflow for **Manage Conflation Rules** is as follows.

1.  **Specify rule storage.**

    Before you can create the rules, you must identify a warehouse
    connection where the rules will be stored.

2.  **Add feature class rules.**

    Feature class rules include feature class matches, attribute
    filters, attribute comparisons, and conflate data rules.

3.  **Add geometry rules.**

    Geometry rules define the tolerances used in linking features
    together.
