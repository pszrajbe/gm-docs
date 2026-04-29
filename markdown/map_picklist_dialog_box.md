##### Map Picklist Dialog Box {#t342898 .heading5}

This dialog box displays when you select the **Map Picklist** button
from the **Attribute Mapping** dialog box.  The **Map Picklist** button
can be selected when the selected source or target attribute (field) has
values that are contained in picklists.  The **Map Picklist** dialog box
lets you map the picklist values for the source attribute to the target
attribute.  Or, if only one feature class has an associated picklist,
you can map a constant to a picklist by typing the value into the dialog
box directly.

### Dialog Box Options {#dialog-box-options .heading3}

The **Value** and **Description** lists display the **Source attribute**
and **Target attribute** picklist value/description pairs that are
available to be mapped.

![](o343015.png){#f343015 .hgdalloutputslinkedgeomediatemplate
height="23" width="30" vspace="0" hspace="0" align="bottom" border="0"}
**(Add)**

Lets you add a picklist mapping after selecting a source pair and target
pair.

![](o343024.png){#f343024 .hgdalloutputslinkedgeomediatemplate
height="23" width="26" vspace="0" hspace="0" align="bottom" border="0"}
**(Delete)**

Lets you delete a picklist mapping by selecting the mapped pair in the
**Mappings** grid and then by selecting this button.

**Mappings**

This grid displays all of the source attribute and target attribute
value/description pairs that have been mapped.\
\
**Find Exact**\
\
Attempts to create mapped pairs from source and target attributes based
on matching values only (descriptions do not have to match).

**Map Unmapped As Null**

This button will create picklist mappings for all the unmapped code
values to a null. The target value for such mappings is shown as "\[Null
Value\]".

**Remove Null Mappings**

This button will remove all the "\[Null Value\]" mappings from the
mappings list.

**OK**

Saves the settings on the **Map Picklist** dialog box.

**Cancel**

Does not save the settings on the **Map Picklist** dialog box.
