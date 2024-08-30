<explain-block title="fluent_booking/availability_schedules">
Get all availabilities

**Parameters**
- `$schedules`

**Usage:**
```php 
add_action('fluent_booking/availability_schedules', function($schedules) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/availability_schedule_created">
This will run after schedule has been created

**Parameters**
- `$schedule`

**Usage:**
```php 
add_action('fluent_booking/availability_schedule_created', function($schedule) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/availability_schedule_cloned">
This will run after schedule has been cloned

**Parameters**
- `$schedule`

**Usage:**
```php 
add_action('fluent_booking/availability_schedule_cloned', function($schedule) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/avaibility_schedule_updated">
This will run after schedule has been updated

**Parameters**
- `$schedule`

**Usage:**
```php 
add_action('fluent_booking/avaibility_schedule_updated', function($schedule) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/before_delete_availability_schedule">
This will run before delete schedule

**Parameters**
- `$schedule`

**Usage:**
```php 
add_action('fluent_booking/before_delete_availability_schedule', function($schedule) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/after_delete_availability_schedule">
This will run before delete schedule

**Parameters**
- `$id` Schedule ID

**Usage:**
```php 
add_action('fluent_booking/after_delete_availability_schedule', function($id) {
   // Do you staffs here
});
```
</explain-block>
