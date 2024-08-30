# Calendar Model

| DB Table Name | {wp_db_prefix}_fcal_calendars                                          |
|---------------|------------------------------------------------------------------------|
| Schema        | <a :href="$withBase('/database/#fc-campaigns-table')">Check Schema</a> |
| Source File   | fluent-booking-pro/app/Models/Calendar.php                             |
| Name Space    | FluentBooking\App\Models                                               |
| Class         | FluentBooking\App\Models\Calendar                                      |

## Attributes
<table class="nowrap">
   <thead>
      <tr>
         <th>Attribute</th>
         <td>Data Type</td>
         <td>Comment</td>
      </tr>
   </thead>
   <tbody>
      <tr>
         <th>id</th>
         <td>Integer</td>
         <td></td>
      </tr>
      <tr>
         <th>hash</th>
         <td>String</td>
         <td></td>
      </tr>
      <tr>
         <th>user_id</th>
         <td>Integer</td>
         <td></td>
      </tr>
      <tr>
         <th>account_id</th>
         <td>Integer</td>
         <td></td>
      </tr>
      <tr>
         <th>parent_id</th>
         <td>Integer</td>
         <td></td>
      </tr>
      <tr>
         <th>title</th>
         <td>String</td>
         <td></td>
      </tr>
      <tr>
         <th>slug</th>
         <td>String</td>
         <td></td>
      </tr>
      <tr>
         <th>media_id</th>
         <td>Integer</td>
         <td></td>
      </tr>
      <tr>
         <th>description</th>
         <td>Text</td>
         <td></td>
      </tr>
      <tr>
         <th>settings</th>
         <td>Text</td>
         <td></td>
      </tr>
      <tr>
         <th>status</th>
         <td>String</td>
         <td></td>
      </tr>
      <tr>
         <th>type</th>
         <td>String</td>
         <td></td>
      </tr>
      <tr>
         <th>event_type</th>
         <td>String</td>
         <td></td>
      </tr>
      <tr>
         <th>account_type</th>
         <td>String</td>
         <td></td>
      </tr>
      <tr>
         <th>visibility</th>
         <td>String</td>
         <td></td>
      </tr>
      <tr>
         <th>author_timezone</th>
         <td>String</td>
         <td></td>
      </tr>
      <tr>
         <th>max_book_per_slot</th>
         <td>Integer</td>
         <td></td>
      </tr>
      <tr>
         <th>created_by</th>
         <td>Integer</td>
         <td></td>
      </tr>
      <tr>
         <th>created_at</th>
         <td>Date Time</td>
         <td></td>
      </tr>
      <tr>
         <th>updated_at</th>
         <td>Date Time</td>
         <td></td>
      </tr>
   </tbody>
</table>

## Usage
Please check <a href="/database/models/">Model Basic</a> for Common methods.

### Accessing Attributes

```php 

$calendar = FluentBooking\App\Models\Calendar::find(1);

$calendar->id; // returns id
$calendar->type; // returns type
.......
```

## Relations
This model has the following relationships that you can use

### event
Access the associated event of a model

- return `FluentBooking\App\Models\CalendarSlot` Model Collection

#### Example:
```php 
// Accessing Event
$calendarEvent = $calendar->event;

// Get Calendars which has status: active
$calendars = FluentBooking\App\Models\Calendar::whereHas('event', function($query) {
    $query->where('status', 'active');
})->get();

// Get Calendars which does not have status: active
$calendars = FluentBooking\App\Models\Calendar::whereDoesntHave('event', function($query) {
    $query->where('status', 'active');
})->get();

```

<hr />

## Methods
Along with Global Model methods, this model has few helper methods.

### subscribeBySegment($settings, $limit, $offset)

Subscribe contacts to a campaign

- Parameters
  - $settings `array`
  - $limit `boolean`|`int` Default: false
  - $offset `int` Default: 0
- Returns `array`

#### Usage
```php 
$response = $campaign->subscribeBySegment($settings, 10, 2);
```

### getSubscribersModel($settings)
Get Contact's model by campaign settings

- Parameters
  - $settings `array`
- Returns `array`

#### Usage
```php 
$contactModel = $campaign->getSubscribersModel($settings);
```

### getSubscriberIdsBySegmentSettings($settings, $limit, $offset)
Get contact's ids by campaign settings

- Parameters
  - $settings `array`
  - $limit `boolean`|`int` Default: false
  - $offset `int` Default: 0
- Returns `array`

#### Usage
```php 
$subscriberIds = $campaign->getSubscriberIdsBySegmentSettings($settings, 10, 2);
```

### getSubscriberIdsCountBySegmentSettings($settings, $status)
Get Unsubscribe reason if contact unsubscribe and provide feedback

- Parameters
  - $settings `array`
  - $status `string` Default: subscribed
- Returns `int`

#### Usage
```php 
$total = $campaign->getSubscriberIdsCountBySegmentSettings($settings, 'subscribed');
```

### getSubQueryForLisTorTagFilter($query, $ids, $table, $objectType)
Get the sub-query by list or tag filtering

- Parameters
  - $query `object`
  - $ids `array`
  - $table `string`
  - $objectType `string`
- Returns `object` 

#### Usage
```php 
$query = $campaign->getSubQueryForLisTorTagFilter($query, [1,2,3], 'tags', 'FluentCrm\App\Models\Tag');
```

### getSubscribeIdsByList($items, $status, $limit, $offset)
Get the contact list which has provided lists

- Parameters
  - $items `array`
  - $status `string` Default: subscribed
  - $limit `boolean`|`int` Default: false
  - $offset `int` Default: 0
- Returns `boolean`

#### Usage
```php 
$isInTags = $campaign->getSubscribeIdsByList($items, 'subscribed', 20, 2);
```

### getSubscribeIdsByListCount($items, $status, $limit, $offset)
Get the contact list count which has provided lists

- Parameters
  - $items `array`
  - $status `string` Default: subscribed
  - $limit `boolean`|`int` Default: false
  - $offset `int` Default: 0
- Returns `boolean`

#### Usage
```php 
$total = $campaign->getSubscribeIdsByListCount($items, 'subscribed', 20, 2);
```

### getSubscribeIdsByListModel($items, $status, $limit, $offset)
Get the contact list by list model

- Parameters
  - $items `array`
  - $status `string` Default: subscribed
  - $limit `boolean`|`int` Default: false
  - $offset `int` Default: 0
- Returns  `array`

#### Usage
```php 
$subscriberIds = $campaign->getSubscribeIdsByListModel($items, 'subscribed', 20, 2);
```

### subscribe($subscriberIds, $emailArgs, $isModel)
Subscribe contact to campaign 

- Parameters
  - $subscriberIds `array`
  - $emailArgs `array` extra campaign_email args
  - $isModel `boolean` if the $subscriberIds is collection or not
- Returns `array`

#### Usage
```php 
$updatedSubscriberIds = $campaign->subscribe([1,2,5], [], false);
```

### unsubscribe($subscriberIds)
Remove contacts from a Campaign

- Parameters
  - $subscriberIds `array` 
- Returns `boolean`

#### Usage
```php 
$result = $campaign->unsubscribe([1,2,3]);
```

### guessEmailSubject($listIds)
Guess the subject by probability formula

- Parameters
  - $listIds array
- Returns `object` or `null`

#### Usage
```php 
$campaign->guessEmailSubject();
```

### getParsedText($text, $subscriber)
Parse shortcodes of contact's info

- Parameters
  - $text `string`
  - $subscriber `array`
  - Returns `string`

#### Usage
```php 
$campaign->getParsedText('{{contact.first_name}}', $subscriber);
```

### filterDuplicateSubscribers($subscriberIds, $subscribers)
Filter all duplicate subscribers

- Parameters
  - $subscriberIds `array`
  - $subscribers `array`
- Returns `array`

#### Usage
```php 
$subscriberIds = $campaign->filterDuplicateSubscribers([1,2,3], $subscribers);
```

### archive()
Archive campaign

- Parameters
  - none
- Returns `boolean`

#### Usage
```php 
$result = $campaign->archive();
```



### getUtmParams()
Get utm params [utm_source, utm_medium, utm_campaign, utm_term, utm_content]

- Parameters
  - none
- Returns `array`

#### Usage
```php 
$utm = $campaign->getUtmParams();
```

### stats
Get Campaign's utm records

- Parameters
  - none
- Returns `array`

#### Usage
```php 
$campaignStats = $campaign->stats();
```

### getEmailCount()
get email counts of campaign

- Parameters
  - none
- Returns `int`

#### Usage
```php 
$total = $campaign->getEmailCount();
```

### maybeDeleteDuplicates()
to remove duplicate records of campaign

- Parameters
  - none
- Returns `object` FluentCrm\App\Models\Campaign

#### Usage
```php 
$campaign = $campaign->maybeDeleteDuplicates();
```

### getHash()
Get campaign's hash

- Parameters
  - none
- Returns `string`

#### Usage
```php 
$hash = $campaign->getHash();
```

### deleteCampaignData()
Delete campaign's data

- Parameters
  - none
- Returns `object` FluentCrm\App\Models\Campaign

#### Usage
```php 
$campaign = $campaign->deleteCampaignData();
```
