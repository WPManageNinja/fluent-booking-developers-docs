# FluentBooking Action Hooks

<Badge type="tip" vertical="top" text="FluentBooking Core" /> <Badge type="warning" vertical="top" text="Intermediate" />

FluentBooking has many interesting filter hooks that let developers change default settings and even extend FluentBooking with
new functionality.

## What are Action Hooks

Action hooks are used to run custom code when certain events occur.
 
## Available of Action Hooks in FluentBooking
 
### Calendar Specific
<hr />

!!!include(./src/hooks/actions/_calendar_hooks.md)!!!
 
### Booking Specifics
<hr />

!!!include(./src/hooks/actions/_booking_hooks.md)!!!

### Availability Specifics
<hr />

!!!include(./src/hooks/actions/_availability_hooks.md)!!!

### Setting Specifics
<hr />

!!!include(./src/hooks/actions/_setting_hooks.md)!!!


<explain-block title="fluent_booking/refresh_remote_calendar_group_members_{$driver}">

**Possible Hook**
- `fluent_booking/refresh_remote_calendar_group_members_google_calendar`
- `fluent_booking/refresh_remote_calendar_group_members_zoom`

**Parameters**
- `$config`
- `$booking` Booking Model
- `$allGroupBookings`
- `$isRescheduling`

**Usage:**
```php 
add_action('fluent_booking/refresh_remote_calendar_group_members_{$driver}', function($config, $booking, $allGroupBookings, $isRescheduling) {
   // Do you staffs here
}, 10, 4);
```
</explain-block>

<explain-block title="fluent_booking/create_remote_calendar_event_{$driver}">

**Possible Hook**
- `fluent_booking/refresh_remote_calendar_group_members_google_calendar`
- `fluent_booking/refresh_remote_calendar_group_members_zoom`

**Parameters**
- `$config`
- `$booking` Booking Model

**Usage:**
```php 
add_action('fluent_booking/create_remote_calendar_event_{$driver}', function($config, $booking) {
   // Do you staffs here
}, 10, 2);
```
</explain-block>

