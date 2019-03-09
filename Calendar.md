- **UUID**: `ec149021-ce45-40e9-aeee-08f86e4746a7`
- **Variable name**: `CALENDAR`

## Description
Calendar app can hold up to 8 upcoming events, display them and send notifications about them.

## Calendar Event (Cargo)
Calendar event is a special kind of push notification with `CalendarEventAdd` flag (16) and following data.

|Position|Contents|Format|
|--------|--------|------|
|0|Title length (up to 20)|ushort16|
|1|Location length (up to 160)|ushort16|
|2|Event start time|filetime encoded as long int|
|3|Notification time (minutes before event)|ushort16|
|4|Duration (minutes)|ushort16|
|5|Accepted state|byte|
|6|All day|byte|
|7|Event category|byte|
|8|Padding|Two empty bytes|
|9|Title and location|char[], each char is followed by empty byte|

### Accepted State
Accepted state can have one of these values:

|Value|Description|
|-----|-----------|
|0|Accepted|
|1|Tentative|
|2|Free|

### Event Category
Event category can have one of these values:

|Value|Description|
|-----|-----------|
|0|No Special Formatting|
|1|Cancelled|
|2|Microsoft Health event|

## Calendar Event (Envoy)
TODO: add support for Envoy calendar events as it's completely different (uses protobuff).

## Sync flow
1. Phone asks Band to clear tile by sending `CargoNotification` command with `GenericClearTile` (there is also `CalendarClear`, not sure what's the difference really) flag and Calendar app's GUID as payload.
2. Band clears the tile on device.
3. Phone sends up to 8 notifications with `CalendarEventAdd` flag, GUID and serialized `CalendarEvent` data.