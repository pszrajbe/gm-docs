#### Validate Geometry {#t341662 .heading4}

Use **Validate Geometry** to detect
[anomalies](anomaly_definitions.htm "Anomaly Types Detected"){#h341921
.jumptemplate target="_self"} for all the features in one or more
feature classes.  You can set an option to auto correct anomalies found
during this procedure.  By default, all the [standard
anomalies](standard_anomalies.htm "Standard Anomalies (Geometric Validation)"){#h341958
.jumptemplate target="_self"} are selected for validation, but you can
select any set of individual anomalies.

The [specialized (custom)
anomalies](specialized_anomalies.htm "Specialized Anomalies (Geometric Validation)"){#h341959
.jumptemplate target="_self"} and some of the [Z (height)
anomalies](z_(height)_anomalies.htm "Z (Height) Anomalies (Geometric Validations)"){#h341960
.jumptemplate target="_self"} are characterized by
tolerances/parameters. During this procedure, you can set
tolerances/parameters for those anomalies.  During validation,
measurements are made on the input geometry to determine if the
conditions defined by the tolerances/parameters are met.  When the
conditions are met, an anomaly is found.  For example, for a **Loop in
line**, if the size of the loop is less than the supplied tolerance (the
value you entered for the **Area** property), the loop defines an
anomaly.
