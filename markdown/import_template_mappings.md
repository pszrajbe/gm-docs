##### Import Template Mappings Dialog Box {#t342896 .heading5}

The **Import Template Mappings** dialog box is displayed after a new
warehouse has been selected for importing a template.

### Tabs {#tabs .heading3}

[Source
Mapping](source_mapping_tab.htm "Source Mapping Tab (Import Template Mappings)"){#h343120
.jumptemplate target="_self"}

[Target
Mapping](target_mapping_tab.htm "Target Mapping Tab (Import Template Mappings)"){#h343121
.jumptemplate target="_self"}

**OK**

Completes the import by updating the feature set and mapping information
in the new transformation warehouse based on the mappings you defined.
 The Import **Template Mappings** dialog box is dismissed, and the new
transformation warehouse is opened.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The following validation occurs
when you click **OK** on the **Import Template Mappings** dialog box:

- The product first checks whether the source and target feature classes
  are properly mapped in the **Source Mapping** and **Target Mapping**
  tabs of the dialog box. If some feature sets are not mapped properly,
  a message appears that asks whether to delete the feature sets. If you
  click **Yes**, the feature sets are deleted.
- Tthe feature sets are validated, and any transformations that are
  defined in the feature sets are validated.
- The attribute mappings are checked to see whether the source and
  target attributes are present in the respective connections. If they
  are not present, the attribute mapping is deleted and a corresponding
  message is displayed. Finally, the new transformation warehouse with
  updated feature sets, attribute mappings and connections is opened.

**Cancel**

Dismisses the **Import Template Mapping** dialog box and closes any open
transformation warehouses.  The new transformation warehouse that you
have specified is created, but it is empty.
