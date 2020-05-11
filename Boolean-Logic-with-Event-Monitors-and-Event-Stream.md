# Overview

Event monitors allow users to be alerted based on a particular search query. You'll likely encounter customers using boolean logic (`AND`, `NOT`, `OR`) to filter really specific events in their search query. Logically, you'll use the Event Stream as a means of filtering your events before creating the monitor. Unfortunately this doesn't always line up with the full capabilities of the event monitor. In this KB, we'll go over specifics and caveats. 

* [Event Stream](#event-stream)
* [Event Monitor](#event-monitor)

# Event Stream

The search capabilities of the event stream are limited. Clicking on the search bar and pressing `More search help -->` will provide the following information:

<img src="https://p-qkfgo2.t2.n0.cdn.getcloudapp.com/items/xQuWvkGY/Image%202020-04-20%20at%203.44.40%20PM.png?v=3a599141ff03d248bb089f0ad80a1e65" width="600">

* The biggest limitation is that you **CANNOT use both AND & OR** when searching for tags which a lot of customers will try to do 
* If you look in the network tab and search for `tags_execution:`, you’ll find that it’ll choose `and` or `or` depending on the search. It's also possible that refreshing will cause the query to default to all `AND`s via a comma. 
  
Here's an example:

<img src="https://p-qkfgo2.t2.n0.cdn.getcloudapp.com/items/z8uxwovO/Image%202020-04-20%20at%202.51.37%20PM.png?v=9d2aa01ca6cce6ac8e08eedf33137a6a" width="400">


We have a feature request to enable both `AND` & `OR` usage:

https://trello.com/c/piSug6gi/642-feature-request-be-able-to-use-and-with-or-logic-when-filtering-events?menu=filter&filter=label:Tier%200


# Event Monitor

When filtering for events in an event monitor, we'll support both string search and the use of `AND`, `OR`, and `NOT`. This is done in the search section below: 

<img src="https://p-qkfgo2.t2.n0.cdn.getcloudapp.com/items/12uy7plp/Image%202020-05-10%20at%208.47.50%20PM.png?v=9d572271c66e741b66dc98cd8dc782de" width="800">

* **Note:** If the org ID is below `187256`, you’ll need to enable the `adv_event_queries` FF found [here](https://github.com/DataDog/consul-config/blob/master/datadog/us1.prod.dog/features/adv_event_queries)  

* This flag also enables the usage of double quotes in the string search

Unlike the event stream, it’s possible to use both `AND` & `OR` in the search query. The caveat is that the events shown in the event stream via monitor alerts may not be accurate due to limitations of using both `AND` & `OR`.  

**Example:**

Query: `events('priority:all "aks-agentpool-21451434-vmss000000" OR ( "STOP" AND "fraud-prevention-api" )').rollup('count').last('5m') > 25`


<img src="https://p-qkfgo2.t2.n0.cdn.getcloudapp.com/items/6qu5mJpv/Image%202020-04-08%20at%204.50.56%20PM.png?v=24c9204a13abef7e71a0cab6a0ef4b80" width="900">

If we click on `28 events triggered for this event`, we'll be brought to the event stream where it'll try to use the same monitor query to return results. Because `AND` & `OR` logic doesn’t work properly here, the number doesn’t match with what's shown in the monitor notification. 

<img src="https://p-qkfgo2.t2.n0.cdn.getcloudapp.com/items/xQuWPExp/Image%202020-04-08%20at%204.46.59%20PM.png?v=d1a24bc77619bf92d29b24bd1c6b454c" width="500">

However based on testing, the monitor still works as intended and matches the query defined in the monitor for alerting.


# Wiki
Author: Anthony Lam   

Category: KB/Monitors

Date: 2019-5-10