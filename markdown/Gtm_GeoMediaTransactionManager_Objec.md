# Transaction Object

### Description

The GeoMedia **Transaction** object is the Oracle Object Model LTT Data
Server\'s Transaction extension Application Programmer Interface (API).
The API contains groups of related methods that facilitate revision set
creation and utilization. This extension is intended to be used by
custom applications in order to develop user-defined long-term
transaction workflows.

The Transaction extension is an automated object that exposes methods to
support long-term transactions and to control access to the information
stored in the tables managed by the Oracle LTT data server. This allows
applications to manipulate (create, delete, activate, close, and view)
revision sets as well as to create custom commands for committing and
discarding data.

[]{#validtime}

#### Valid Time Methods

*Valid Time* lets you associate time ranges with each feature to
indicate the time in which the feature is valid. A Valid Time range must
be set in order to govern which instances of a feature are seen through
the views. Also, the Valid Time range is used when features are inserted
or modified to determine the time range in which the new feature or
modifications is valid.

The [**EditValidTimeRange**](Gtm_EditValidTimeRange_method.htm),
[**GetValidTime**](Gtm_GetValidTime_method.htm),
[**GetValidTimeCaptureMode**](Gtm_GetValidTimeCaptureMode_method.htm),
[**SetValidTime**](Gtm_SetValidTime_method.htm), and
[**SetValidTimeCaptureMode**](Gtm_SetValidTimeCaptureMode_method.htm)
methods are used to control Valid Time functionality.
