# Notification Object

### Description

The **Notification** object is a recordset extension object. Methods and
properties of the **Notification** object determine if database changes
affect the recordset and allow the recordset's membership to be brought
up to date with changes in the database.

### Remarks

The **Notification** object is obtained by using the
**GRecordset.GetExtension** method as follows:

Dim NotificationObj As Notification

Set NotificationObj = GRec.GetExtension(\"Notification\")
