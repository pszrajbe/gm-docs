### Geometric Validation {#t341660 .heading3}

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
This topic applies to GeoMedia Advantage and Professional Tiers.

Use **Validate Geometry** to detect geometric
[anomalies](anomaly_definitions.htm "Anomaly Types Detected"){#h341921
.jumptemplate target="_self"} for all of the features within selected
feature classes.  *Geometric anomalies* are anomalies contained within
the geometry of a feature.  They do not include anomalies that exist due
to the relationship of one feature geometry to another.  The results of
the anomaly detection are output as a dynamic queue and/or query.

![exclamation_point_icon](769380.png){#f769380_1
.embeddedgiffiletemplate height="32" width="32" vspace="0" hspace="0"
align="bottom" border="0"}  It is strongly recommended that you use
Validate Geometry to correct any geometric problems that may exist in
your data (for example, zero-area areas and zero-length lines) before
using [Validate
Connectivity](overview_of_validate_connectivity.htm "Validate Connectivity"){#h343994
.jumptemplate target="_self"}.

### Automatic Correction {#automatic-correction .heading3}

Many anomalies can be *auto corrected* (automatically corrected) as they
are encountered during geometric validation.  When the **Auto correct**
option is selected for an anomaly, the software attempts to correct it.
 If the anomaly cannot be automatically corrected, it is output to the
specified queue and/or query.  If the anomaly is automatically
corrected, it is not output.  You cannot undo Validate Geometry or any
auto corrections it makes.
