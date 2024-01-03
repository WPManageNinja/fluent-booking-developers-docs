# Database Model Basic

## Introduction
FluentBooking ORM provides a beautiful, simple ActiveRecord implementation for working with database tables. Each database table has a corresponding "Model" which is used to interact with that table. Models allow you to query for data in db tables, as well as insert new records into the table.

::: warning NOTE
FluentBooking offers helper functions and methods to interact with FluentBooking's database so you may use those things instead of Models directly. We are documenting these for our internal usage and very-high level usage by 3rd-party developers.
:::


## Built-in FluentBooking DB Models
All the built-in database models are available at

- `FluentBooking\App\Models\`

In this Article we will use `FluentBooking\App\Models\Calendar` model as an example.

## Retrieving Models
Think of each Eloquent model as a powerful query builder allowing you to fluently query the database table associated with the model. For example:

```php
<?php
$calendars = FluentBooking\App\Models\Calendar::all();

foreach ($calendars as $calendar) {
    echo $calendar->title;
}

```

### Adding Additional Constraints

The ORM all method will return all of the results in the model's table. Since each model serves as a query builder, you may also add constraints to queries, and then use the get method to retrieve the results:

```php 
$calendars = FluentBooking\App\Models\Calendar::where('status', 'active')
        ->limit(10)
        ->skip(2)
        ->get();
```

## Retrieving Single Models / Aggregates

Of course, in addition to retrieving all of the records for a given table, you may also retrieve single records using find or first. Instead of returning a collection of models, these methods return a single model instance:

```php
// Retrieve a model by its primary key...
$calendars = FluentBooking\App\Models\Calendar::find(4);
 
// Retrieve the first model matching the query constraints...
$calendar = FluentBooking\App\Models\Calendar::where('status', 'active')->first();
```

You may also call the find method with an array of primary keys, which will return a collection of the matching records:

```php
$calendars = FluentBooking\App\Models\Calendar::find([1,2,3]);
 ```

## Retrieving Aggregates

You may also use the count, sum, max, and other aggregate methods available. These methods return the appropriate scalar value instead of a full model instance:
```php
$count = FluentBooking\App\Models\Calendar::where('status', 'active')->count();

$max = FluentBooking\App\Models\Calendar::where('status', 'active')->max('id');
```

Available aggregate methods such as `count`, `max`, `min`, `avg`, and `sum`.


# Inserting & Updating Models

## Inserts
To create a new record in the database, create a new model instance, set attributes on the model, then call the save method:

```php 
$calendar = FluentBooking\App\Models\Calendar::create([
        'title'      => '10 Minutes Meeting',
        'duration'   => 15,
        'event_type' => 'single',
        'status'     => 'active',
        'calendar_id' => 4,
        'user_id'     => 1   
]);
```

## Updates

You can update a model few different way. You can assign property and then call `save()` method

```php 
$calendar = FluentBooking\App\Models\Calendar::find(4);

$calendar->description = 'Hello There!';
$calendar->save();
```

You can also update with an array

```php 
$calendar = FluentBooking\App\Models\Calendar::find(4);

$calendar->update([
    'description' => 'Hello There!'
]);
```

# Accessing Attributes

You can just call the database table column name for accessing the attributes

```php 
$calendar = FluentBooking\App\Models\Calendar::find(4);

$title       = $calendar->title;
$description = $calendar->description;
```

# Deleting Models

To delete a model, call the delete method on a model instance:

```php 
  $calendar = FluentBooking\App\Models\Calendar::find(4);
  $calendar->delete();
```

### Deleting Models By Query

Of course, you may also run a delete statement on a set of models. In this example, we will delete all flights that are marked as inactive. Like mass updates, mass deletes will not fire any model events for the models that are deleted:

```php
FluentBooking\App\Models\Calendar::where('status', 'inactive')->delete();
```

# Relationships
Database tables are often related to one another.
Each Model has predefined relationships and you will find those in the individual model documentation.

```php 

$calendar = FluentBooking\App\Models\Calendar::find(4);

// These will return corresponding Booking collection
$calendarBookings = $calendar->bookings;

```
