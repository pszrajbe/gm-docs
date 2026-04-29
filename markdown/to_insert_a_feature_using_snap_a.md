## To Insert a Feature Using Snap and Break {#t131206 .heading2}

Before using this command, the feature class must have been previously
created.

1.  Activate the map window in which you want to insert a feature.

2.  Click **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage and GeoMedia Essentials).

3.  On the [Insert
    Feature](feature_placement_dockable_contrpro.htm "Feature Placement Dockable Control"){#h131123
    .jumptemplate target="_self"} dockable control, select the class of
    the feature you want to insert.

4.  Select the **Break linear features** option on the [Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"} tab of the **Options** dialog box.

5.  In the map window, do one of the following:

    - If the feature is a
      [linear](javascript:toggleInline('130914') "linear geometry"){#h130914
      .expandinginlinetemplate target="_self"}[ A line on a map that
      represents the location of a feature.]{#d130914 .expandinginline
      style="display:none"} feature, click the first point, continue
      placing points, and then snap to another feature to complete
      placement.
    - If the feature is an
      [area](161982.htm#o131094 "area geometry"){#h131093 .jumptemplate
      target="_self"} feature, click the first point, continue placing
      points, and then snap to another feature.

    When the break option is selected, linear features that are snapped
    to by the new digitized feature will be broken into two features,
    and the attributes of the original feature are copied to the feature
    created by the break. If you snap to and break an existing feature
    and you are digitizing a linear feature, then the feature being
    digitized is automatically completed. The break option will not
    apply to the area or compound features, or to geometry collections.

6.  Turn the break option off by clicking the **Break linear features**
    button on the **Vector \>
    [Options](options_toolbar.htm "Options Group in GeoMedia Professional and GeoMedia Advantage"){#h130922
    .jumptemplate target="_self"}** group (GeoMedia Professional and
    GeoMedia Advantage).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Select the **Maintain coincidence** option from the **Placement and
  Editing** tab to allow you to snap to a feature and place a coincident
  point on the feature snapped to.
- With the **Break linear features** option selected on the **Placement
  and Editing** tab of the **Options** dialog box, when you snap to
  another feature, you can break only the linear features that are in
  the same feature class (**Break same feature class only**), or you can
  break linear features in all feature classes (**Break all feature
  classes**). Linear features in geometry collections cannot be broken.
