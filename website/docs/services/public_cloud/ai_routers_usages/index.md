--- 
title: ai_routers_usages
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_routers_usages
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_routers_usages resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_routers_usages</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_routers_usages" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.ai_routers_usages" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

successful operation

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
    <td><CopyableCode code="buckets" /></td>
    <td><code>array</code></td>
    <td>The window in equal slices, oldest first</td>
</tr>
<tr>
    <td><CopyableCode code="cost" /></td>
    <td><code>number</code></td>
    <td>Cost of the window in `currencyCode`, as the AI router project estimates it from the platform's price list. The provider's invoice is authoritative.</td>
</tr>
<tr>
    <td><CopyableCode code="currency_code" /></td>
    <td><code>string</code></td>
    <td>Currency of every cost of the window, including the costs of its slices, routers and deployments (EUR) (wire: currencyCode)</td>
</tr>
<tr>
    <td><CopyableCode code="deployments" /></td>
    <td><code>array</code></td>
    <td>The traffic by deployment</td>
</tr>
<tr>
    <td><CopyableCode code="errors" /></td>
    <td><code>integer</code></td>
    <td>Client requests the application got no answer for, the refused and the failed ones together</td>
</tr>
<tr>
    <td><CopyableCode code="failed" /></td>
    <td><code>integer</code></td>
    <td>Client requests that failed on the gateway's or the upstream's side, answered with a 5xx status</td>
</tr>
<tr>
    <td><CopyableCode code="p_50_ms" /></td>
    <td><code>integer</code></td>
    <td>Median request duration, in milliseconds (wire: p50Ms)</td>
</tr>
<tr>
    <td><CopyableCode code="p_95_ms" /></td>
    <td><code>integer</code></td>
    <td>95th percentile of the request duration, in milliseconds (wire: p95Ms)</td>
</tr>
<tr>
    <td><CopyableCode code="refused" /></td>
    <td><code>integer</code></td>
    <td>Client requests turned away with a 4xx status, such as an unknown model, a rate limit, a malformed body or a refused key</td>
</tr>
<tr>
    <td><CopyableCode code="requests" /></td>
    <td><code>integer</code></td>
    <td>Client requests received in the window</td>
</tr>
<tr>
    <td><CopyableCode code="routers" /></td>
    <td><code>array</code></td>
    <td>The traffic per router that clients asked for</td>
</tr>
<tr>
    <td><CopyableCode code="since" /></td>
    <td><code>string (date-time)</code></td>
    <td>Start of the window</td>
</tr>
<tr>
    <td><CopyableCode code="until" /></td>
    <td><code>string (date-time)</code></td>
    <td>End of the window</td>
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
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-since"><code>since</code></a>, <a href="#parameter-until"><code>until</code></a></td>
    <td>Returns the client requests of the AI router project between `since` and `until`. The window defaults to the last 24 hours. The answer gives their count, the refused and the failed ones, cost and latency, in 24 equal slices, by router asked and by deployment. The cost leaves out the calls the platform pays for. (Alpha version)</td>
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
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
</tr>
<tr id="parameter-router_project_id">
    <td><CopyableCode code="router_project_id" /></td>
    <td><code>string</code></td>
    <td>Router project ID (wire: routerProjectId)</td>
</tr>
<tr id="parameter-since">
    <td><CopyableCode code="since" /></td>
    <td><code>string (date-time)</code></td>
    <td>Start of the window. Defaults to 24 hours before the end of the window.</td>
</tr>
<tr id="parameter-until">
    <td><CopyableCode code="until" /></td>
    <td><code>string (date-time)</code></td>
    <td>End of the window. Defaults to now.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

Returns the client requests of the AI router project between `since` and `until`. The window defaults to the last 24 hours. The answer gives their count, the refused and the failed ones, cost and latency, in 24 equal slices, by router asked and by deployment. The cost leaves out the calls the platform pays for. (Alpha version)

```sql
SELECT
buckets,
cost,
currency_code,
deployments,
errors,
failed,
p_50_ms,
p_95_ms,
refused,
requests,
routers,
since,
until
FROM ovh.public_cloud.ai_routers_usages
WHERE router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
AND since = '{{ since }}'
AND until = '{{ until }}'
;
```
</TabItem>
</Tabs>
