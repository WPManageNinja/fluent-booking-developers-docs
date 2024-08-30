<explain-block title="fluent_booking/before_creating_schedule">
This action runs before schedule booking

**Parameters**
- `$bookingData`
- `$postedData`
- `$calendarEvent`

**Usage:**
```php 
add_action('fluent_booking/before_creating_schedule', function($bookingData, $postedData, $calendarEvent) {
   // Do you staffs here
}, 10, 3);
```
</explain-block>

<explain-block title="fluent_booking/after_creating_schedule">
This action runs when a contact clicks a smartlink. This hook fires after the associate tags, lists actions fired.

**Parameters**
- `$booking` Booking Model
- `$postedData`
- `$calendarEvent`

**Usage:**
```php 
add_action('fluent_booking/after_creating_schedule', function($booking, $postedData, $calendarEvent) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/before_patch_booking_schedule">
This action runs when before patchBooking

**Parameters**
- `$booking` Booking Model
- `$data`

**Usage:**
```php 
add_action('fluent_booking/before_patch_booking_schedule', function($booking, $data) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/after_patch_booking_schedule">
This action runs when after patchBooking

**Parameters**
- `$booking` Booking Model
- `$oldSBooking`

**Usage:**
```php 
add_action('fluent_booking/after_patch_booking_schedule', function($booking, $oldSBooking) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/booking_schedule_{$status}">


**Possible Hooks**
- `fluent_booking/booking_schedule_cancelled`
- `fluent_booking/booking_schedule_scheduled`
- `fluent_booking/booking_schedule_completed`

**Parameters**
- `$booking` Booking Model
- `$bookingEvent`

**Usage:**
```php 
add_action('fluent_booking/booking_schedule_{$status}', function($booking, $bookingEvent) {
   if(is_numeric($subscriber)) {
     $subscriber = fluentCrmApi('contacts')->getContact($subscriber);
   }
   
   // Do you staffs
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/before_delete_booking">
This action runs before delete booking

**Parameters**
- `$booking`

**Usage:**
```php 
add_action('fluent_booking/before_delete_booking', function($booking) {
   // Do you staffs
});
```
</explain-block>

<explain-block title="fluent_booking/after_delete_booking">
This action runs after delete booking

**Parameters**
- `$bookingId`

**Usage:**
```php 
add_action('fluent_booking/after_delete_booking', function($bookingId) {
   // Do you staffs
});
```
</explain-block>

<explain-block title="fluent_booking/booking_schedule_completed">
This action runs when a booking will be scheduled

**Parameters**
- `$booking`
- `$bookingEvent`

**Usage:**
```php 
add_action('fluent_booking/booking_schedule_completed', function($booking, $bookingEvent) {
   // Do you staffs
});
```
</explain-block>
