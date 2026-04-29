# Application

[Application ]{style="font-weight: bold;"}is the top-level object in the
GeoMedia automation hierarchy that represents a single instance of
GeoMedia. It contains methods and properties to control the application
through automation. This object is available only when *GeoMedia.exe* is
running.

[Typelib:]{style="font-weight: bold;"} GeoMedia  
[ProgID:]{style="font-weight: bold;"} GeoMedia.Application

+--------------------------------------+--------------------+----------+
| Properties:                          |                    |          |
+--------------------------------------+--------------------+----------+
| Accelerators                         | Object             | r        |
+--------------------------------------+--------------------+----------+
| ActiveWindow                         | Object             | r        |
+--------------------------------------+--------------------+----------+
| Application                          | Object             | r        |
+--------------------------------------+--------------------+----------+
| AppMainhWnd                          | Long               | r        |
+--------------------------------------+--------------------+----------+
| Caption                              | String             | r/w      |
+--------------------------------------+--------------------+----------+
| Categories                           | Object             | r        |
+--------------------------------------+--------------------+----------+
| CompanyName                          | String             | r/w      |
+--------------------------------------+--------------------+----------+
| DefaultFilePath                      | String             | r/w      |
+--------------------------------------+--------------------+----------+
| DockableControls                     | Object             | r        |
+--------------------------------------+--------------------+----------+
| Document                             | Object             | r        |
+--------------------------------------+--------------------+----------+
| FullName                             | String             | r        |
+--------------------------------------+--------------------+----------+
| Height                               | Long               | r/w      |
+--------------------------------------+--------------------+----------+
| HelpFileName                         | String             | r        |
+--------------------------------------+--------------------+----------+
| Left                                 | Long               | r/w      |
+--------------------------------------+--------------------+----------+
| MenuBars                             | Object             | r        |
+--------------------------------------+--------------------+----------+
| Name                                 | String             | r        |
+--------------------------------------+--------------------+----------+
| OLEServerBusyTimeout                 | Long               | r/w      |
+--------------------------------------+--------------------+----------+
| Parent                               | Object             | r        |
+--------------------------------------+--------------------+----------+
| Path                                 | String             | r        |
+--------------------------------------+--------------------+----------+
| PreferenceSet                        | Object             | r        |
+--------------------------------------+--------------------+----------+
| StatusBarVisible                     | Boolean            | r/w      |
+--------------------------------------+--------------------+----------+
| ToolBars                             | Object             | r        |
+--------------------------------------+--------------------+----------+
| Top                                  | Long               | r/w      |
+--------------------------------------+--------------------+----------+
| UnitsOfMeasure                       | Object             | r        |
+--------------------------------------+--------------------+----------+
| Version                              | String             | r        |
+--------------------------------------+--------------------+----------+
| Visible                              | Boolean            | r/w      |
+--------------------------------------+--------------------+----------+
| Width                                | Long               | r/w      |
+--------------------------------------+--------------------+----------+
| Windows                              | Object             | r        |
+--------------------------------------+--------------------+----------+

 

+------------------------------+---------------------------------------+
| Methods:                     |                                       |
+------------------------------+---------------------------------------+
| BeginInterruptProcessing     |                                       |
+------------------------------+---------------------------------------+
| BeginProgressBar             |                                       |
+------------------------------+---------------------------------------+
| BeginWaitCursor              |                                       |
+------------------------------+---------------------------------------+
| CreateService                | \[in\] String progID,\                |
|                              | \[out\] Object ppService              |
+------------------------------+---------------------------------------+
| EndInterruptProcessing       |                                       |
+------------------------------+---------------------------------------+
| EndProgressBar               |                                       |
+------------------------------+---------------------------------------+
| EndWaitCursor                |                                       |
+------------------------------+---------------------------------------+
| GetStatusBar                 | \[in\] Long nPanel,\                  |
|                              | \[out\] String pbstrText              |
+------------------------------+---------------------------------------+
| Help                         | \[in, optional\] Variant helpfile,\   |
|                              | \[in, optional\] Variant helpID,\     |
|                              | \[in, optional\] Variant helpstring   |
+------------------------------+---------------------------------------+
| InvokeCommand                | \[in\] BSTR progID                    |
+------------------------------+---------------------------------------+
| LoadCustomizedSettings       | \[in\] BSTR Filename                  |
+------------------------------+---------------------------------------+
| New                          | \[in, optional\] Variant template,\   |
|                              | \[in, optional\] Variant clsid,\      |
|                              | \[in, optional\] Variant connect,\    |
|                              | \[out\] Object ppDocument             |
+------------------------------+---------------------------------------+
| NewDockableControl           | \[in\] String bstrProgID\             |
|                              | \[in\] String bstrCaption\            |
|                              | \[in\] Long nInitialDockedPos\        |
|                              | \[in\] Long nRestrictionMask\         |
|                              | \[out\] Object ppDockableControl      |
+------------------------------+---------------------------------------+
| Open                         | \[in, optional\] Variant Name,\       |
|                              | \[in, optional\] Variant clsid,\      |
|                              | \[in, optional\] Variant connect,\    |
|                              | \[out\] Object ppDocument             |
+------------------------------+---------------------------------------+
| PollInterrupt                | \[out\] Boolean bPollInterrupt        |
+------------------------------+---------------------------------------+
| Quit                         |                                       |
+------------------------------+---------------------------------------+
| RestoreWaitCursor            |                                       |
+------------------------------+---------------------------------------+
| SaveCustomizedSettings       | \[in\] BSTR FileName                  |
+------------------------------+---------------------------------------+
| SetProgressBarPosition       | \[in\]Long position                   |
+------------------------------+---------------------------------------+
| SetProgressBarRange          | \[in\]Long lower,\                    |
|                              | \[in\]Long upper                      |
+------------------------------+---------------------------------------+
| SetStatusBar                 | \[in\] String bstrText,\              |
|                              | \[in\]Long nPanel                     |
+------------------------------+---------------------------------------+

 

+-------------------------------+--------------------------------------+
| **Events**                    |                                      |
+-------------------------------+--------------------------------------+
| AfterDockableControlHide      | \[in\] Object dockableControl\       |
|                               | \[in\] Boolean canceled              |
+-------------------------------+--------------------------------------+
| AfterDockableControlDelete    | \[in\] Object dockableControl\       |
|                               | \[in\] Boolean canceled              |
+-------------------------------+--------------------------------------+
| AfterDockableControlNew       | \[in\] Object dockableControl\       |
|                               | \[in\] Boolean canceled              |
+-------------------------------+--------------------------------------+
| AfterDockableControlShow      | \[in\] Object dockableControl\       |
|                               | \[in\] Boolean canceled              |
+-------------------------------+--------------------------------------+
| AfterDocumentClose            | \[in\] Boolean canceled              |
+-------------------------------+--------------------------------------+
| AfterDocumentOpen             | \[in\] Boolean canceled              |
+-------------------------------+--------------------------------------+
| AfterDocumentSave             | \[in\] Boolean canceled              |
+-------------------------------+--------------------------------------+
| AfterWindowDelete             | \[in\] String caption\               |
|                               | \[in\] Boolean canceled              |
+-------------------------------+--------------------------------------+
| ApplicationExitCanceled       |                                      |
+-------------------------------+--------------------------------------+
| BeforeApplicationExit         | \[out\] Boolean cancel               |
+-------------------------------+--------------------------------------+
| BeforeDockableControlHide     | \[in\] Object dockableControl\       |
|                               | \[out\] Boolean cancel               |
+-------------------------------+--------------------------------------+
| BeforeDockableControlDelete   | \[in\] Object dockableControl\       |
|                               | \[out\] Boolean cancel               |
+-------------------------------+--------------------------------------+
| BeforeDockableControlNew      | \[in\] String progID\                |
|                               | \[out\] Boolean cancel               |
+-------------------------------+--------------------------------------+
| BeforeDockableControlShow     | \[in\] Object dockableControl\       |
|                               | \[out\] Boolean cancel               |
+-------------------------------+--------------------------------------+
| BeforeDocumentClose           | \[out\] Boolean cancel               |
+-------------------------------+--------------------------------------+
| BeforeDocumentOpen            | \[in\] String fileName\              |
|                               | \[out\] Boolean cancel               |
+-------------------------------+--------------------------------------+
| BeforeDocumentSave            | \[in\] String fileName\              |
|                               | \[out\] Boolean cancel               |
+-------------------------------+--------------------------------------+
| BeforeWindowDelete            | \[in\] String caption\               |
|                               | \[out\] Boolean cancel               |
+-------------------------------+--------------------------------------+
| DockableControlGotFocus       | \[in\] Object dockableControl        |
+-------------------------------+--------------------------------------+
| OverrideCommand               | \[in\] String progID\                |
|                               | \[in\] Boolean cancel                |
+-------------------------------+--------------------------------------+
| OverrideMapWindowHover        | \[in\] Object mapWindow\             |
|                               | \[in\] Object                        |
|                               | locatedObjectsCollection\            |
|                               | \[in\] Double worldX\                |
|                               | \[in\] Double worldY\                |
|                               | \[in\] Double worldZ\                |
|                               | \[in, out\] Boolean cancel           |
+-------------------------------+--------------------------------------+
| OverrideMapWindowPopUpMenu    | \[in\] Object mapWindow\             |
|                               | \[in\] Long windowX\                 |
|                               | \[in\] Long windowY\                 |
|                               | \[in, out\] Boolean cancel           |
+-------------------------------+--------------------------------------+
