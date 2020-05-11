Generally, customers can only be alerted for a maximum of 5 failing consecutive runs for their service check. But what if they want to increase this? 

<img src="https://p-qkfgo2.t2.n0.cdn.getcloudapp.com/items/X6uOqnZl/Image%202020-04-08%20at%205.15.02%20PM.png?v=f8a35acdabef559b71d871220c52904c" width="600">

Although this isn’t offered in the UI, it is possible to change this via our API.   Using the [Edit Monitor Details] endpoint, they’ll need to change the query, specifically `last(n)` which represents the counts of consecutive check runs.   In the case, the customer asks how many runs to put for X amount of minutes, this is dependent on how often the check runs. For integrations,  this is generally 15 seconds so if the customer desired 5 minutes of consecutive runs, it’ll be (300 seconds / 15 seconds) or 20 consecutive runs.   
In addition, this will have to match the critical threshold too or you’ll get an error similar to:

`{"errors":["Last field should be larger than or equal to max threshold defined in monitor options”]}`

Customers can easily grab the query/threshold options by retrieving the JSON via the UI by clicking cog icon and hitting “Export”. 

Sample Curl Command: 

```
curl -X PUT \
-H "Content-type: application/json" \
-H "DD-API-KEY: <API_KEY>" \
-H "DD-APPLICATION-KEY: <APP_KEY>" \
-d '{
      "query": "\"postgres.can_connect\".over(\"host:abc\”).last(20).count_by_status()",
      "options": {"thresholds": {"critical": 20}}
}' \
"https://api.datadoghq.com/api/v1/monitor/<MONITOR_ID>” ```
``` 

**Notes:**

* The above curl command will replace the entire threshold object. If there is a WARN or OK threshold, be sure to place it in the parameters. 
