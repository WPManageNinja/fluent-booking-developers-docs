

<explain-block title="fluent_booking/save_client_settings_{$settingsKey}">
This will run when setting will be update

**Possible Hooks**
- `fluent_booking/save_client_settings_google_calendar`
- `fluent_booking/save_client_settings_twilio`

**Parameters**
- `$settings`

**Usage:**
```php 
add_action('fluent_booking/save_client_settings_{$settingsKey}', function($settings) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/disconnect_integration_{$settingsKey}">


**Possible Hooks**
- `fluent_booking/disconnect_integration_google_calendar`

**Parameters**
- `$hostId`

**Usage:**
```php 
add_action('fluent_booking/disconnect_integration_{$settingsKey}', function($hostId) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_calendar/patch_calendar_config_settings_{$objectType}">

**Possible Hooks**
- 

**Parameters**
- `$conflictCheckIds`
- `$meta`
- `$calendar`

**Usage:**
```php 
add_action('fluent_calendar/patch_calendar_config_settings_{$objectType}', function($conflictCheckIds, $meta, $calendar) {
   // Do you staffs here
}, 10, 3);
```
</explain-block>

<explain-block title="fluent_calendar/patch_calendar_additional_settings_{$objectType}">

**Possible Hooks**
- 

**Parameters**
- `$additionalSettings`
- `$meta`
- `$calendar`

**Usage:**
```php 
add_action('fluent_calendar/patch_calendar_additional_settings_{$objectType}', function($additionalSettings, $meta, $calendar) {
   // Do you staffs here
}, 10, 3);
```
</explain-block>

<explain-block title="fluent_calendar/disconnect_remote_calendar_{$objectType}">

**Possible Hooks**
- `fluent_calendar/disconnect_remote_calendar__google_user_token`

**Parameters**
- `$meta`
- `$calendar`

**Usage:**
```php 
add_action('fluent_calendar/disconnect_remote_calendar_{$objectType}', function($meta, $calendar) {
   // Do you staffs here
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/after_disconnect_remote_calendar">

**Parameters**
- `$metaId`
- `$calendar`

**Usage:**
```php 
add_action('fluent_booking/after_disconnect_remote_calendar', function($metaId, $calendar) {
   // Do you staffs here
}, 10, 2);
```
</explain-block>

<explain-block title="fluent_booking/disconnect_general_integration_feed_{$settingsKey}">

**Parameters**
- `$calendar`

**Usage:**
```php 
add_action('fluent_booking/disconnect_general_integration_feed_{$settingsKey}', function($calendar) {
   // Do you staffs here
});
```
</explain-block>

<explain-block title="fluent_booking/payment/payment_settings_update_{$method}">
This will run when payment setting has been updated

**Possible Hook**
- `fluent_booking/payment/payment_settings_update_stripe`

**Parameters**
- `$data`

**Usage:**
```php 
add_action('fluent_booking/payment/payment_settings_update_{$method}', function($data) {
   // Do you staffs here
});
```
</explain-block>
