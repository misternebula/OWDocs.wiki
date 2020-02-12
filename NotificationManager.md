Manages notifications posted to the HUD.

## NotificationManager `SharedInstance` {get; }
_Get the shared NotificationManager. (Use this for posting to HUD!)_

## void `RepostNotification(NotificationData data)`

## void `PostNotification(NotificationData data, [bool pin = false])`
_Post notification to HUD. Set `pin` to true to keep notification pinned to HUD._

## bool `IsPinnedNotification(NotificationData data)`
_Returns `true` if a notification is already pinned._

## void `UnpinNotification(NotificationData data)`
_Unpins the given notification._

## void `RegisterNotifiable(INotifiable notifiable)`

## void `UnregisterNotifiable(INotifiable notifiable)`