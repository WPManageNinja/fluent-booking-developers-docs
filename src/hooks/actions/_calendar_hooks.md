<explain-block title="fluent_booking/before_create_calendar">
This action runs before a calendar created

**Parameters**
- $data
- $calendar Calendar Model

**Usage:**
```php 
add_action('fluent_booking/before_create_calendar', function($data, $calendar) {
   // Do whatever you want with the newly before created calendar
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/after_create_calendar">
This action runs when a calendar created

**Parameters**
- $calendar Calendar Model

**Usage:**
```php 
add_action('fluent_booking/after_create_calendar', function($calendar) {
   // Do whatever you want with the newly created $calendar
}, 10, 1);
```
</explain-block>

<explain-block title="fluent_booking/after_create_calendar_slot">
This action runs when new event have been created to a calendar

**Parameters**
- `$slot`
- `$calendar` Calendar Model

**Usage:**
```php 
add_action('fluent_booking/after_create_calendar_slot', function($slot, $calendar) {
   // Do whatever you want here
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/before_update_calendar">
This action runs when calendar have been updated

**Parameters**
- `$calendar` Calendar Model
- `$data`

**Usage:**
```php 
add_action('fluent_booking/before_update_calendar', function($calendar, $data) {
   // Do whatever you want with here
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/after_update_calendar">
This action runs when tags have been removed from a contact

**Parameters**
- `$data` 
- `$calendar` Calendar Model

**Usage:**
```php 
add_action('fluent_booking/after_update_calendar', function($calendar, $data) {
   // Do whatever you want with here
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/before_create_event">
This action runs when before event have been created

**Parameters**
- `$calendar` Calendar Model
- `$data` array 

**Usage:**
```php 
add_action('fluent_booking/before_create_event', function($calendar, $data) {
   // Do whatever you want with here
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/after_update_event">
This action hook fires when a event has been updated

**Parameters**
- `$event`

**Usage:**
```php 
add_action('fluent_booking/after_update_event', function($event) {
   // You can do run your code here
}, 10, 1);
```
</explain-block>

<explain-block title="fluent_booking/before_delete_calendar_event">
This action hook fires before event delete

**Parameters**
- `$calendarEvent`
- `$calendar`

**Usage:**
```php 
add_action('fluent_booking/before_delete_calendar_event', function($calendarEvent, $calendar) {
   // do run your code here
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/after_delete_calendar_event">
This action hook fires after event delete

**Parameters**
- `$calendarEventId`
- `$calendar`

**Usage:**
```php 
add_action('fluent_booking/after_delete_calendar_event', function($calendarEventId, $calendar) {
   // do run your code here
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/before_delete_calendar">
This action hook fires before calendar delete

**Parameters**
- `$calendar` Calendar Model

**Usage:**
```php 
add_action('fluent_booking/before_delete_calendar', function($calendar) {
   // You can do run your code here
}, 10, 1);
```
</explain-block>

<explain-block title="fluent_booking/after_delete_calendar">
This action hook fires after calendar delete


**Parameters**
- `$calendarId` Calendar ID

**Usage:**
```php 
add_action('fluent_booking/after_delete_calendar', function($calendarId) {
   // You can do run your code here
}, 10, 1);
```
</explain-block>

