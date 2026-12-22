--- 
title: available_plans
hide_title: false
hide_table_of_contents: false
keywords:
  - available_plans
  - ovh_cloud_connect
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the available_plans resource in the ovh ovh_cloud_connect service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>available_plans</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="available_plans" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.ovh_cloud_connect.available_plans" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

OVHcloud Connect plan, compared with the current plan of the service

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="product_name" /></td>
    <td><code>string</code></td>
    <td>Name of the OVHcloud Connect product delivered with the plan (wire: productName)</td>
</tr>
<tr>
    <td><CopyableCode code="available" /></td>
    <td><code>boolean</code></td>
    <td>Whether the plan can be ordered now</td>
</tr>
<tr>
    <td><CopyableCode code="bandwidth" /></td>
    <td><code>string</code></td>
    <td>Bandwidth of the plan, as in the plan code (for example `500m` or `10g`)</td>
</tr>
<tr>
    <td><CopyableCode code="capacity" /></td>
    <td><code>integer</code></td>
    <td>Bandwidth of the plan in Mbps</td>
</tr>
<tr>
    <td><CopyableCode code="change" /></td>
    <td><code>string</code></td>
    <td>Position of the plan against the current plan. `current`: the plan in use. `downgrade`: a lower bandwidth. `upgrade`: a higher bandwidth. (current, downgrade, upgrade)</td>
</tr>
<tr>
    <td><CopyableCode code="plan_code" /></td>
    <td><code>string</code></td>
    <td>Plan code to order (wire: planCode)</td>
</tr>
<tr>
    <td><CopyableCode code="reason" /></td>
    <td><code>string</code></td>
    <td>Human-readable reason why the plan is not available. The wording may change. Null when the plan is available.</td>
</tr>
<tr>
    <td><CopyableCode code="reason_code" /></td>
    <td><code>string</code></td>
    <td>Code of the reason why the plan is not available. `bandwidthChangeDelay`: the last bandwidth change is less than 12 hours old. `commitment`: the service is under commitment and cannot lower its bandwidth before the end of the commitment. `nniCapacity`: the provider interconnection does not have enough free capacity for the increase. `sameBandwidth`: the plan has the current bandwidth. `vxcRateLimit`: the rate limit of the customer Megaport VXC is above the bandwidth of the plan. Lower it first. Null when the plan is available. (bandwidthChangeDelay, commitment, nniCapacity, sameBandwidth, vxcRateLimit) (wire: reasonCode)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Returns the current plan of the service and the plans it can move to. Each plan gives its bandwidth, its change against the current plan and whether it can be ordered now. When it cannot, it gives the reason. Only Megaport services and OVHcloud Connect Direct services at 1 Gbps or 10 Gbps can change plan. Any other service, or a service that is not active, gets an HTTP 400 error.</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-api_host">
    <td><CopyableCode code="api_host" /></td>
    <td><code>string</code></td>
    <td>The OVHcloud API host. Selected by OVH_ENDPOINT (ovh-eu, ovh-ca or ovh-us; default ovh-eu). (default: api.eu.ovhcloud.com, x-stackQL-envVarSelector: &#123;"envVar":"OVH_ENDPOINT","default":"ovh-eu","values":&#123;"ovh-eu":"api.eu.ovhcloud.com","ovh-ca":"api.ca.ovhcloud.com","ovh-us":"api.us.ovhcloud.com"&#125;&#125;)</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string (uuid)</code></td>
    <td>Service name (wire: serviceName)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

Returns the current plan of the service and the plans it can move to. Each plan gives its bandwidth, its change against the current plan and whether it can be ordered now. When it cannot, it gives the reason. Only Megaport services and OVHcloud Connect Direct services at 1 Gbps or 10 Gbps can change plan. Any other service, or a service that is not active, gets an HTTP 400 error.

```sql
SELECT
product_name,
available,
bandwidth,
capacity,
change,
plan_code,
reason,
reason_code
FROM ovh.ovh_cloud_connect.available_plans
WHERE service_name = '{{ service_name }}' -- required
;
```
</TabItem>
</Tabs>
