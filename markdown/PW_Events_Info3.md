# Additional Information on GAssociationRoleClass Events

When errors occur from the events being processed, it is up to the event
handler to decide on the next appropriate action. It will use the
*vbCanceled* output parameter to indicate whether processing should stop
or continue. When an error occurs from the actual method that is
surrounded by the event handlers, the *vbCanceled* parameter will be set
to True. No matter how the method containing the events fails (through
failure in event handlers or through the internal method failing
itself), it will return an error to the client calling the method.
