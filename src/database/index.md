# FluentCRM Database Schema

<Badge type="tip" vertical="top" text="FluentCRM Core" /> <Badge type="warning" vertical="top" text="Advanced" />

FluentBooking use custom database tables to store all the booking data. Here are the list of database tables and it's schema to
understand overall database design and related data attributes of each model.

[//]: # (## Schema Design)

[//]: # (<img :src="$withBase&#40;'/assets/img/schema-design.png'&#41;" alt="Schema Design" />)

## Database Tables

## _fcal_bookings
Storing bookings data
<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>hash</th><td><span title="">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr><th>calendar_id</th><td><span title="">bigint unsigned</span></td><td>
</td></tr><tr><th>event_id</th><td><span title="">bigint unsigned</span></td><td>
</td></tr><tr><th>group_id</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr><th>parent_id</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr><th>host_user_id</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr><th>person_user_id</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr><th>person_contact_id</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>person_time_zone</th><td><span title="utf8mb4_unicode_520_ci">varchar(100)</span> <i>NULL</i></td><td>
</td></tr><tr><th>start_time</th><td><span title="utf8mb4_unicode_520_ci">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr><th>end_time</th><td><span title="utf8mb4_unicode_520_ci">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>slot_minutes</th><td><span title="">int unsigned</span></td><td>
</td></tr><tr class="odd"><th>first_name</th><td><span title="">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>last_name</th><td><span title="">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>email</th><td><span title="">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>message</th><td><span title="">text</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>internal_note</th><td><span title="">text</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>phone</th><td><span title="">varchar(100)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>country</th><td><span title="">varchar(100)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>ip_address</th><td><span title="">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>browser</th><td><span title="">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>device</th><td><span title="">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>other_info</th><td><span title="">longtext</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>location_details</th><td><span title="">longtext</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>cancelled_by</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>status</th><td><span title="">varchar(20)</span> [<b>scheduled</b>]</td><td>
</td></tr><tr class="odd"><th>source</th><td><span title="">varchar(20)</span> [<b>web</b>]</td><td>
</td></tr><tr class="odd"><th>booking_type</th><td><span title="">varchar(20)</span> [<b>scheduling</b>]</td><td>
</td></tr><tr class="odd"><th>event_type</th><td><span title="">varchar(20)</span> [<b>single</b>]</td><td>
</td></tr><tr class="odd"><th>payment_status</th><td><span title="">varchar(20)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>payment_method</th><td><span title="">varchar(20)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>source_url</th><td><span title="">text</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>source_id</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>utm_source</th><td><span title="">varchar(192)</span> <i>NULL</i> []</td><td>
</td></tr><tr class="odd"><th>utm_medium</th><td><span title="">varchar(192)</span> <i>NULL</i> []</td><td>
</td></tr><tr class="odd"><th>utm_campaign</th><td><span title="">varchar(192)</span> <i>NULL</i> []</td><td>
</td></tr><tr class="odd"><th>utm_term</th><td><span title="">varchar(192)</span> <i>NULL</i> []</td><td>
</td></tr><tr><th>created_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>updated_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>

## _fcal_booking_activity Table

This table store the booking activities

<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>booking_id</th><td><span title="">bigint unsigned</span></td><td>
</td></tr><tr><th>parent_id</th><td><span title="utf8mb4_unicode_520_ci">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>created_by</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr><th>status</th><td><span title="">varchar(50) <i>NULL</i> [<b>open</b>]</span></td><td>
</td></tr><tr class="odd"><th>type</th><td><span title="utf8mb4_unicode_520_ci">varchar(50) <i>NULL</i> [<b>activity</b>]</span></td><td>
</td></tr><tr><th>title</th><td><span title="utf8mb4_unicode_520_ci">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>description</th><td><span title="utf8mb4_unicode_520_ci">longtext</span> <i>NULL</i></td><td>
</td></tr><tr><th>created_at</th><td><span title="utf8mb4_unicode_520_ci">timestamp <i>NULL</i></span></td><td>
</td></tr><tr class="odd"><th>updated_at</th><td><span title="utf8mb4_unicode_520_ci">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>


## _fcal_booking_hosts
Storing the booking hosts

<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>booking_id</th><td><span title="utf8mb4_unicode_520_ci">bigint unsigned</span></td><td>
</td></tr><tr><th>user_id</th><td><span title="utf8mb4_unicode_520_ci">bigint unsigned</span></td><td>
</td></tr><tr class="odd"><th>status</th><td><span title="utf8mb4_unicode_520_ci">varchar(20) [<b>confirmed</b>]</span></td><td>
</td></tr><tr><th>created_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>updated_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>

## _fcal_booking_meta
Meta table for booking
<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>booking_id</th><td><span title="utf8mb4_unicode_520_ci">bigint</span> <i>NULL</i></td><td>
</td></tr><tr><th>meta_key</th><td><span title="utf8mb4_unicode_520_ci">varchar(192)</span></td><td>
</td></tr><tr class="odd"><th>value</th><td><span title="utf8mb4_unicode_520_ci">longtext</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>created_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr><th>updated_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>

## _fcal_calendar_events
Table for calendar events
<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>hash</th><td><span title="">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr><th>user_id</th><td><span title="">bigint unsigned</span></td><td>
</td></tr><tr><th>calendar_id</th><td><span title="">bigint unsigned</span></td><td>
</td></tr><tr><th>duration</th><td><span title="">int unsigned</span></td><td>
</td></tr><tr class="odd"><th>title</th><td><span title="utf8mb4_unicode_520_ci">varchar(192)</span></td><td>
</td></tr><tr><th>slug</th><td><span title="utf8mb4_unicode_520_ci">varchar(192)</span></td><td>
</td></tr><tr class="odd"><th>media_id</th><td><span title="utf8mb4_unicode_520_ci">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>description</th><td><span title="utf8mb4_unicode_520_ci">longtext</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>settings</th><td><span title="utf8mb4_unicode_520_ci">longtext</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>availability_type</th><td><span title="utf8mb4_unicode_520_ci">varchar(192)</span> <i>NULL</i> <span title="Default Value">[<b>custom</b>]</span></td><td>
</td></tr><tr class="odd"><th>availability_id</th><td><span title="utf8mb4_unicode_520_ci">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>status</th><td><span title="utf8mb4_unicode_520_ci">varchar(20)</span> <i>NULL</i> <span title="Default Value">[<b>active</b>]</span></td><td>
</td></tr><tr class="odd"><th>type</th><td><span title="utf8mb4_unicode_520_ci">varchar(20)</span> <i>NULL</i> <span title="Default Value">[<b>free</b>]</span></td><td>
</td></tr><tr class="odd"><th>color_schema</th><td><span title="utf8mb4_unicode_520_ci">varchar(100)</span> <i>NULL</i> <span title="Default Value">[<b>default</b>]</span></td><td>
</td></tr><tr class="odd"><th>location_type</th><td><span title="utf8mb4_unicode_520_ci">varchar(100)</span> <i>NULL</i> []</td><td>
</td></tr><tr class="odd"><th>location_heading</th><td><span title="utf8mb4_unicode_520_ci">text</span> <i>NULL</i> </td><td>
</td></tr><tr class="odd"><th>location_settings</th><td><span title="utf8mb4_unicode_520_ci">longtext</span> <i>NULL</i> </td><td>
</td></tr><tr class="odd"><th>event_type</th><td><span title="utf8mb4_unicode_520_ci">varchar(20)</span> <span class="Default Value">[<b>single</b>]</span></td><td>
</td></tr><tr class="odd"><th>is_display_spots</th><td><span title="utf8mb4_unicode_520_ci">tinyint(1)</span> <span class="Default Value">[<b>0</b>]</span></td><td>
</td></tr><tr class="odd"><th>max_book_per_slot</th><td><span title="utf8mb4_unicode_520_ci">int unsigned</span> <span class="Default Value">[<b>1</b>]</span></td><td>
</td></tr><tr><th>created_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>updated_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>

## _fcal_calendars
Calendar table
<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>hash</th><td><span title="">varchar(192)</span> <i>NULL</i></td><td>
</td></tr><tr><th>user_id</th><td><span title="">bigint unsigned</span></td><td>
</td></tr><tr><th>account_id</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>parent_id</th><td><span title="">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr><th>title</th><td><span title="utf8mb4_unicode_520_ci">varchar(192)</span></td><td>
</td></tr><tr><th>slug</th><td><span title="utf8mb4_unicode_520_ci">varchar(192)</span></td><td>
</td></tr><tr class="odd"><th>media_id</th><td><span title="utf8mb4_unicode_520_ci">bigint unsigned</span> <i>NULL</i></td><td>
</td></tr><tr><th>description</th><td><span title="">longtext</span> <i>NULL</i></td><td>
</td></tr><tr><th>settings</th><td><span title="">longtext</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>status</th><td><span title="utf8mb4_unicode_520_ci">varchar(20)</span> <span title="Default value">[<b>active</b>]</span></td><td>
</td></tr><tr class="odd"><th>type</th><td><span title="utf8mb4_unicode_520_ci">varchar(20)</span> <span title="Default value">[<b>simple</b>]</span></td><td>
</td></tr><tr><th>event_type</th><td><span title="utf8mb4_unicode_520_ci">varchar(20)</span> <span title="Default value">[<b>scheduling</b>]</span></td><td>
</td></tr><tr><th>account_type</th><td><span title="utf8mb4_unicode_520_ci">varchar(20)</span> <span title="Default value">[<b>free</b>]</span></td><td>
</td></tr><tr><th>visibility</th><td><span title="utf8mb4_unicode_520_ci">varchar(20)</span> <span title="Default value">[<b>public</b>]</span></td><td>
</td></tr><tr><th>author_timezone</th><td><span title="utf8mb4_unicode_520_ci">timestamp</span> <i>NULL</i> <span title="Default value">[<b>UTC</b>]</span></td><td>
</td></tr><tr><th>max_book_per_slot</th><td><span title="utf8mb4_unicode_520_ci">int unsigned</span> <span title="Default value">[<b>1</b>]</span></td><td>
</td></tr><tr class="odd"><th>created_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr><th>updated_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>


## _fcal_meta
For storing booking settings

<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>object_type</th><td><span title="">verchar(50)</span></td><td>
</td></tr><tr><th>object_id</th><td><span title="">bigint</span> <i>NULL</i></td><td>
</td></tr><tr><th>key</th><td><span title="utf8mb4_unicode_520_ci">varchar(192)</span></td><td>
</td></tr><tr class="odd"><th>value</th><td><span title="utf8mb4_unicode_520_ci">longtext</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>created_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr><th>updated_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>

## _fcal_order_items
This table stores booking order items.
<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>order_id</th><td><span title="">bigint unsigned</span> <span title="Default value">[<b>0</b>]</span></td><td>
</td></tr><tr class="odd"><th>booking_id</th><td><span title="">bigint unsigned</span> <span title="Default value">[<b>0</b>]</span></td><td>
</td></tr><tr><th>item_name</th><td><span title="utf8mb4_unicode_520_ci">text</span></td><td>
</td></tr><tr class="odd"><th>quantity</th><td><span title="utf8mb4_unicode_520_ci">int</span> <span title="Default value">[<b>0</b>]</span></td><td>
</td></tr><tr><th>item_price</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr><th>item_total</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr><th>rate</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr class="odd"><th>line_meta</th><td><span title="utf8mb4_unicode_520_ci">text</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>created_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr><th>updated_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>

## _fcal_orders
This table stores booking orders.

<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>status</th><td><span title="">varchar(20)</span> <span title="Default value">[<b>draft</b>]</span></td><td>
</td></tr><tr><th>parent_id</th><td><span title="utf8mb4_unicode_520_ci">bigint unsigned</span></td><td>
</td></tr><tr class="odd"><th>order_number</th><td><span title="">varchar(255)</span> []</td><td>
</td></tr><tr><th>type</th><td><span title="">varchar(20)</span> <span title="Default value">[<b>sale</b>]</span></td><td>
</td></tr><tr class="odd"><th>customer_id</th><td><span title="utf8mb4_unicode_520_ci">bigint unsigned</span></td><td>
</td></tr><tr><th>payment_method</th><td><span title="utf8mb4_unicode_520_ci">varchar(100)</span></td><td>
</td></tr><tr><th>payment_mode</th><td><span title="utf8mb4_unicode_520_ci">varchar(100)</span></td><td>
</td></tr><tr><th>payment_method_type</th><td><span title="utf8mb4_unicode_520_ci">varchar(100)</span></td><td>
</td></tr><tr><th>payment_method_title</th><td><span title="utf8mb4_unicode_520_ci">varchar(100)</span></td><td>
</td></tr><tr><th>currency</th><td><span title="utf8mb4_unicode_520_ci">varchar(10)</span></td><td>
</td></tr><tr class="odd"><th>subtotal</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr class="odd"><th>discount_tax</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr class="odd"><th>discount_total</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr class="odd"><th>shipping_tax</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr class="odd"><th>shipping_total</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr class="odd"><th>tax_total</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr class="odd"><th>total_amount</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr class="odd"><th>total_paid</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr class="odd"><th>rate</th><td><span title="utf8mb4_unicode_520_ci">decimal(18,9)</span> <span title="Default value">[<b>0.000000000</b>]</span></td><td>
</td></tr><tr><th>note</th><td><span title="utf8mb4_unicode_520_ci">text</span></td><td>
</td></tr><tr><th>ip_address</th><td><span title="utf8mb4_unicode_520_ci">text</span></td><td>
</td></tr><tr class="odd"><th>completed_at</th><td><span title="">datetime</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>refunded_at</th><td><span title="">datetime</span> <i>NULL</i></td><td>
</td></tr><tr><th>uuid</th><td><span title="">varchar(100)</span></td><td>
</td></tr><tr><th>created_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>updated_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>

## _fcal_transactions
Order Transactions table

<table cellspacing="0" class="nowrap">
<thead><tr><th>Column</th><td>Type</td><td>Comment</td></tr></thead>
<tbody><tr><th>id</th><td><span title="">bigint unsigned</span> <i>Auto Increment</i></td><td>
</td></tr><tr class="odd"><th>object_id</th><td><span title="">bigint unsigned</span> <span title="Default value">[<b>0</b>]</span></td><td>
</td></tr><tr><th>object_type</th><td><span title="">varchar(100)</span> []</td><td>
</td></tr><tr><th>transaction_type</th><td><span title="">varchar(255)</span> <i>NULL</i> <span title="Default value">[<b>one_time</b>]</span></td><td>
</td></tr><tr><th>subscription_id</th><td><span title="">int</span> <i>NULL</i></td><td>
</td></tr><tr><th>card_last_4</th><td><span title="">int</span> <i>NULL</i></td><td>
</td></tr><tr><th>card_brand</th><td><span title="">varchar(255)</span> <i>NULL</i></td><td>
</td></tr><tr><th>vendor_charge_id</th><td><span title="">varchar(192)</span> []</td><td>
</td></tr><tr><th>payment_method</th><td><span title="">varchar(100)</span> []</td><td>
</td></tr><tr><th>payment_method_type</th><td><span title="">varchar(100)</span> []</td><td>
</td></tr><tr><th>status</th><td><span title="">varchar(20)</span> []</td><td>
</td></tr><tr><th>total</th><td><span title="">decimal(18,9)</span> <span>[<b>0.000000000</b>]</span></td><td>
</td></tr><tr><th>rate</th><td><span title="">decimal(18,9)</span> <span>[<b>1.00000</b>]</span></td><td>
</td></tr><tr><th>uuid</th><td><span title="">varchar(100)</span> []</td><td>
</td></tr><tr><th>meta</th><td><span title="">json</span> <i>NULL</i></td><td>
</td></tr><tr class="odd"><th>created_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr><tr><th>updated_at</th><td><span title="">timestamp</span> <i>NULL</i></td><td>
</td></tr></tbody></table>