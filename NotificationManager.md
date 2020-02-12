Manages notifications posted to the HUD.

## NotificationManager _SharedInstance_ {get; }
Get the shared NotificationManager. (Use this for posting to HUD!)

## void _RepostNotification(NotificationData data)_

## void _PostNotification(NotificationData data, [bool pin = false])_
Post notification to HUD. Set `pin` to true to keep notification pinned to HUD.

## bool _IsPinnedNotification(NotificationData data)_
Returns `true` if a notification is already pinned.

## void _UnpinNotification(NotificationData data)_
Unpins the given notification.

## void _RegisterNotifiable(INotifiable notifiable)_

## void _UnregisterNotifiable(INotifiable notifiable)_