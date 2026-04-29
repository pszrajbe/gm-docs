# PreferenceSet Property

### Description

The **PreferenceSet** property provides preferences for initialization.
Additionally, the control modifies these preferences as the control is
manipulated. These preferences are saved as user preferences.

The following chart describes the specific preferences used by the
control:

  --------------------------------------- -----------------------------------
  **Preference**\                         **Description**\

  *CoordinatesType\*                      Determines whether displayed or
                                          entered coordinates are geographic,
                                          projected, projected distance
                                          azimuth, projected distance
                                          bearing, true distance azimuth, or
                                          true distance bearing.\
                                          Possible values include:\
                                          **0** = Geographic\
                                          **1** = Projected\
                                          **2** = Projected Distance,
                                          Azimuth\
                                          **3** = Projected Distance,
                                          Bearing\
                                          **4** = True Distance, Azimuth\
                                          **5** = True Distance, Bearing\

  *CoordinatesUpdateOnMouseMove\*         Updates the coordinates field when
                                          the user moves the mouse over a Map
                                          View.\
                                          Possible values include: **True**,
                                          **False**.\
                                          Note that using the
                                          **MouseEventsToIgnore** property to
                                          disable mouse move processing
                                          overrides the action of this
                                          preference.\

  *CoordinatesUpdateOnClick\*             Updates the coordinates field when
                                          user left clicks on a MapView.\
                                          Possible values include: **True**,
                                          **False**.\
                                          Note that regardless of the setting
                                          of this preference, the world
                                          coordinates of the left-click
                                          location will be saved as the
                                          *Anchor point* for use by relative
                                          (distance and azimuth/bearing) type
                                          coordinates. However, using the
                                          **MouseEventsToIgnore** property to
                                          disable mouse click processing
                                          overrides both this setting of the
                                          *Anchor point* and the action of
                                          this preference.\

  *CoordinatesClearAfterEnter\*           Determines whether the coordinates
                                          field should be cleared after user
                                          presses \<enter\> after keying in
                                          coordinates (when used with
                                          GeoMedia Professional and GeoMedia
                                          Professional-based industry
                                          products).\
                                          Possible values include: **True**,
                                          **False**.\

  *CoordinatesUseAlternateCoordSystem\*   Determines whether or not the
                                          Alternate Coordinate System will be
                                          used (instead of the MapView\'s
                                          coordinate system) for all display
                                          of precision coordinates and
                                          interpretation of precision keyins
                                          (when enabled).\
                                          Possible values include: **True**,
                                          **False**.\
                                          Note that regardless of the setting
                                          of this preference, the Alternate
                                          Coordinate System can only be used
                                          if it has been correctly defined
                                          and housed within the
                                          **AltCoordSystemPath** named
                                          \"Transformation to Alternate
                                          Readout-Keyin CS\" found within the
                                          MapView\'s CoordSystemsMgr\'s
                                          AltCoordSystemPaths collection.\
  --------------------------------------- -----------------------------------

### Syntax

object.**PreferenceSet**

### Elements

**object**

Required. The **GMPrecisionCoordinate** object.

### DataType

Read-write Object

### Remarks
