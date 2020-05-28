# What is a Service Check Monitor? 

Service check monitors are for monitoring service checks which may either come from one of our integrations or from a custom check. Regardless, they should all show up under the Check Summary page in the Datadog platform: 

![](https://p-qkfgo2.t2.n0.cdn.getcloudapp.com/items/GGuk7Ov6/Image%202020-05-11%20at%206.29.06%20PM.png?v=d2facc275aca2bedc25f89c433f6cce8)

**Related Documentation:** 

* [Service Check Overview](https://docs.datadoghq.com/developers/service_checks/#overview)
* [Creating a Service Check](https://docs.datadoghq.com/developers/service_checks/agent_service_checks_submission/#pagetitle)


# Increasing Failures
Generally, customers can only be alerted for a maximum of 5 failing consecutive runs for their service check. But what if they want to increase this? 

<img src="https://p-qkfgo2.t2.n0.cdn.getcloudapp.com/items/X6uOqnZl/Image%202020-04-08%20at%205.15.02%20PM.png?v=f8a35acdabef559b71d871220c52904c" width="600">


## Solution
Although this isn’t offered in the UI, it is possible to change this via our API. 

  Using the [Edit Monitor Details](https://docs.datadoghq.com/api/v1/monitors/#edit-a-monitor) endpoint, they’ll need to change the following query parameters: 

* `last(n)` which represents the counts of consecutive check runs. 
* `{"thresholds": {"critical": n}}` to match this count as well in `options`

**Tip:** You can easily grab the query/threshold options by retrieving the JSON via the UI by clicking cog icon and hitting “Export”. 

**Sample Curl Command:**  

The below example increases the amount of consecutive check runs to 20:

```
curl -X PUT \
-H "Content-type: application/json" \
-H "DD-API-KEY: <API_KEY>" \
-H "DD-APPLICATION-KEY: <APP_KEY>" \
-d '{
      "query": "\"postgres.can_connect\".over(\"host:abc\").last(20).count_by_status()",
      "options": {"thresholds": {"critical": 20}}
}' \
"https://api.datadoghq.com/api/v1/monitor/<MONITOR_ID>” 
```

**Resulting Query:**

![](https://p-qkfgo2.t2.n0.cdn.getcloudapp.com/items/4guy6rPg/Image%202020-05-28%20at%206.04.22%20PM.png?v=ba41b906f545ae47eff4cc5533915990)


**Notes:**

* The above curl command will replace the entire threshold object. If there is a WARN or OK threshold, be sure to place it in the parameters. 
* Any additional parameters defined in the original monitor settings will also need to be defined in the curl command
* If the the value of `last(n)` doesn't match the critical threshold , an error will show up similar to:
`{"errors":["Last field should be larger than or equal to max threshold defined in monitor options”]}`

### What if my customer asks what to put based on time? 
  In the case, the customer asks how many runs to put for X amount of minutes, this is dependent on how often the check runs. For integrations,  this is generally 15 seconds so if the customer desired 5 minutes of consecutive runs, it’ll be `300 seconds / 15 seconds` or `20` consecutive runs.   

**Note: A monitor's group isn't added if there aren't enough OKs or Criticals in a row. For a new group to be added, it must meet the `last` number required for OK or critical.

# Wiki
Author: Anthony Lam   
Category: KB/Monitors
Date: 2019-5-10