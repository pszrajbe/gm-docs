#### Creating and Managing Categories {#t131066 .heading4}

**Categories** lets you group feature classes, queries, spatial filter
reference features, attached data, and spatial model results (hereafter
referred to as \"features\") into categories in a structured way.  Thus,
you can create your own customized logical model of your data as a
complement to the physical model represented by the warehouse-resident
feature classes and GeoWorkspace-resident queries and spatial model
results built upon those feature classes.  This lets you take control of
what you want to see and helps you organize your data.  Once
categorized, you need not bother about connections or the source of your
data.  You can think of these categories as user interface shortcuts
only; they do not form actual parts of the warehouse data model.

The **Categories** command provides you with great flexibility in
category creation as you group features.  You can include a set of
features into more than one category, and features can also appear in
none of the categories.  Categories can contain feature classes from
multiple warehouse connections, including read-only connections, and the
connections are hidden to simplify category organization and
presentation.

No distinction is drawn between feature classes, queries, reference
features, attached data, and spatial model results within a category.
 In addition, you can nest categories in folders that in turn can have
subfolders representing individual categories, and each such category
subfolder can in turn have sub-categories to continue the nesting as
required for your organizational plan.  You also have flexibility in
naming categories by the aliasing the name for a set of features as well
as the aliasing of attribute names.  Finally, you can share your
categories within the enterprise through GeoWorkspace templates and
libraries.

Through the
**[Categories](categories_dialog_box.htm "Categories Dialog Box"){#h131067
.jumptemplate target="_self"}** dialog box, you can easily manage your
categories and their contents.  You can create and delete categories,
add features to them, edit their properties, rename/alias categories and
attributes, move and copy categories and their contents in the treeview,
and organize and expand the treeview nesting.

To Create a Category and Add Features

1.  Select **Manage Data \> Feature Data \> Categories**.

2.  On the
    **[Categories](categories_dialog_box.htm "Categories Dialog Box"){#h131067_2
    .jumptemplate target="_self"}** dialog box, click **New Category**.

3.  On the **[New
    Category](new_category_category_properties_dialog_box.htm "New Category/Category Properties Dialog Box"){#h131069
    .jumptemplate target="_self"}** dialog box, type the appropriate
    category name.

4.  *Optional:*  Type a category description.

5.  Click **OK** to create the category.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} To create a
    sub-category, select the category and then repeat Steps 2 -- 5.

6.  Optional:  To edit the name and/or to add a description, select a
    category, click **Properties,** and make your changes on the
    **[Properties](new_category_category_properties_dialog_box.htm "New Category/Category Properties Dialog Box"){#h131069_2
    .jumptemplate target="_self"}** dialog box; then click **OK**.

7.  To add features to the category, select the category; then click
    **Add Features**.

8.  On the **[Add
    Features](add_features_dialog_box.htm "Add Features Dialog Box"){#h131071
    .jumptemplate target="_self"}** dialog box, , expand the appropriate
    nodes; then check the appropriate check boxes for the sets of
    features to add.

9.  Click **OK** to return to the **Categories** dialog box.

###  {#section .heading3}

To Edit Feature Class and Query Properties

1.  Select **Manage Data \> Feature Data \> Categories**.
2.  Select the appropriate features within a category.
3.  Click **Properties**.
4.  On the **[Feature Class
    Properties](feature_class_properties_(categories)_dialog_box.htm "Feature Class Properties (Categories) Dialog Box"){#h131077
    .jumptemplate target="_self"}** or **[Query
    Properties](query_properties_(categories)_dialog_box.htm "Query Properties (Categories) Dialog Box"){#h131079
    .jumptemplate target="_self"}** dialog box, edit the **Name** and/or
    **Description** fields; then click **OK**.

To Manage Attributes of Features

1.  Select **Manage Data \> Feature Data \> Categories**.
2.  Select the appropriate features within a category.
3.  Click **Attributes**.
4.  On the **[Output
    Attributes](output_attributes_dialog_box.htm "Output Attributes Dialog Box"){#h131073
    .jumptemplate target="_self"}** (**Attributes of \<features\>**)
    dialog box, check or uncheck the appropriate Attributes check
    box(es) for the selected feature.  (Geometry fields cannot be
    removed).
5.  To reorder an attribute, select the attribute; then use the up/down
    arrows to the right of the **Attributes** list.
6.  To rename an attribute, select the attribute; then click
    **Rename**. (Geometry fields cannot be renamed).
7.  On the **[Rename
    Attribute](rename_attribute_dialog_box.htm "Rename Attribute Dialog"){#h131075
    .jumptemplate target="_self"}** dialog box, type the new name; then
    click **OK**.
8.  Click **OK** on the **Output Attributes** dialog box.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Working with Categories](131657.htm){target="_self"}                 |
|                                                                       |
| [Categories Attribute Aliasing](609633.htm){target="_self"}           |
+-----------------------------------------------------------------------+
