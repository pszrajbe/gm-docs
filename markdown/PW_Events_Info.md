# Additional Information on GFeatureClass Events

If the *vbCancel* output parameter is set to True within one of the
*Before* events, the object firing the event will cancel the activity,
but it will still call all of the subordinate *After* events whose
*Before* was called and that returned False for the parameter
*Canceled*. It is the responsibility of the *After* events to clean up
anything done in the *Before* events when a cancel has occurred.

In addition, ordering can only be set by the order in which the event
handlers are added. Processing will be *First in, First executed* for
*Before* event handlers, and *First in, Last executed* for *After* event
handlers. When an event handler is called, the event logic for the
instance, defined uniquely by table name and key, is disabled so that
the event logic for the same row cannot be called until the event has
finished processing. When the actual method such as Update fails, the
*After* operations will be called with the vbCancel property set to
true.

The *objGFeature* argument to event handlers cannot be updated, deleted,
or moved to a different row. In other words, setting **Bookmark** or
**KeyAttributeValues** or calling **AddNew**, **Edit**, **Update**, or
**Delete** will raise an error from this object.
