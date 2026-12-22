--- 
title: ai_routers_requests
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_routers_requests
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_routers_requests resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_routers_requests</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_routers_requests" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.ai_routers_requests" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier of the request. It is also sent in the `x-air-request-id` header of the answer.</td>
</tr>
<tr>
    <td><CopyableCode code="key_id" /></td>
    <td><code>string</code></td>
    <td>Identifier of the client key the request presented (wire: keyId)</td>
</tr>
<tr>
    <td><CopyableCode code="key_name" /></td>
    <td><code>string</code></td>
    <td>Name of the client key the request presented, as it was then (wire: keyName)</td>
</tr>
<tr>
    <td><CopyableCode code="attempts" /></td>
    <td><code>array</code></td>
    <td>Upstream attempts, in order. A failed attempt is followed by the attempt on the next candidate. Omitted when the request is read in a listing.</td>
</tr>
<tr>
    <td><CopyableCode code="classifiers" /></td>
    <td><code>array</code></td>
    <td>Answers the routing got from the classifiers it called. Omitted when the request is read in a listing, or when the routing called no classifier.</td>
</tr>
<tr>
    <td><CopyableCode code="completion_tokens" /></td>
    <td><code>integer</code></td>
    <td>Completion tokens, summed over the attempts (wire: completionTokens)</td>
</tr>
<tr>
    <td><CopyableCode code="cost" /></td>
    <td><code>number</code></td>
    <td>Cost of the request in `currencyCode`, as the AI router project estimates it from the platform's price list. The provider's invoice is authoritative.</td>
</tr>
<tr>
    <td><CopyableCode code="currency_code" /></td>
    <td><code>string</code></td>
    <td>Currency of cost (EUR) (wire: currencyCode)</td>
</tr>
<tr>
    <td><CopyableCode code="decision" /></td>
    <td><code>array</code></td>
    <td>Account of the routing for the attempt the request ended on, one line per step, naming the step paths of the tree as the AI router project wrote them. Omitted when the request is read in a listing, or when the request was answered before any routing.</td>
</tr>
<tr>
    <td><CopyableCode code="deployment" /></td>
    <td><code>string</code></td>
    <td>Name of the deployment that served the request. Omitted when `outcome` is not `SERVED`.</td>
</tr>
<tr>
    <td><CopyableCode code="duration_ms" /></td>
    <td><code>integer</code></td>
    <td>Time from the request's arrival to the end of its answer, in milliseconds (wire: durationMs)</td>
</tr>
<tr>
    <td><CopyableCode code="error_code" /></td>
    <td><code>string</code></td>
    <td>Error code the AI router project answered the client with, in the OpenAI style, such as `request_refused` or `service_unavailable`. Omitted when the request was served or replied to. (wire: errorCode)</td>
</tr>
<tr>
    <td><CopyableCode code="model" /></td>
    <td><code>string</code></td>
    <td>Name the client put in the `model` field of the request, which is the router it asked for</td>
</tr>
<tr>
    <td><CopyableCode code="outcome" /></td>
    <td><code>string</code></td>
    <td>Where the request ended. `SERVED`: served by the deployment named in `deployment`. `REPLIED`: answered by the tree with a fixed message. `REFUSED`: refused by the tree. `REJECTED`: the AI router project answered an error before any attempt. `FAILED`: every attempt failed. (FAILED, REFUSED, REJECTED, REPLIED, SERVED)</td>
</tr>
<tr>
    <td><CopyableCode code="prompt_tokens" /></td>
    <td><code>integer</code></td>
    <td>Prompt tokens, summed over the attempts (wire: promptTokens)</td>
</tr>
<tr>
    <td><CopyableCode code="served_router" /></td>
    <td><code>string</code></td>
    <td>Name of the router whose routing served the request. It is the router asked for, or the router it handed the request to. (wire: servedRouter)</td>
</tr>
<tr>
    <td><CopyableCode code="started_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the AI router project received the request (wire: startedAt)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>integer</code></td>
    <td>HTTP status the AI router project answered the client with</td>
</tr>
<tr>
    <td><CopyableCode code="streamed" /></td>
    <td><code>boolean</code></td>
    <td>Whether the client asked for a streamed answer</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A request a client sent to an AI router project, as its request log records it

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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier of the request. It is also sent in the `x-air-request-id` header of the answer.</td>
</tr>
<tr>
    <td><CopyableCode code="key_id" /></td>
    <td><code>string</code></td>
    <td>Identifier of the client key the request presented (wire: keyId)</td>
</tr>
<tr>
    <td><CopyableCode code="key_name" /></td>
    <td><code>string</code></td>
    <td>Name of the client key the request presented, as it was then (wire: keyName)</td>
</tr>
<tr>
    <td><CopyableCode code="attempts" /></td>
    <td><code>array</code></td>
    <td>Upstream attempts, in order. A failed attempt is followed by the attempt on the next candidate. Omitted when the request is read in a listing.</td>
</tr>
<tr>
    <td><CopyableCode code="classifiers" /></td>
    <td><code>array</code></td>
    <td>Answers the routing got from the classifiers it called. Omitted when the request is read in a listing, or when the routing called no classifier.</td>
</tr>
<tr>
    <td><CopyableCode code="completion_tokens" /></td>
    <td><code>integer</code></td>
    <td>Completion tokens, summed over the attempts (wire: completionTokens)</td>
</tr>
<tr>
    <td><CopyableCode code="cost" /></td>
    <td><code>number</code></td>
    <td>Cost of the request in `currencyCode`, as the AI router project estimates it from the platform's price list. The provider's invoice is authoritative.</td>
</tr>
<tr>
    <td><CopyableCode code="currency_code" /></td>
    <td><code>string</code></td>
    <td>Currency of cost (EUR) (wire: currencyCode)</td>
</tr>
<tr>
    <td><CopyableCode code="decision" /></td>
    <td><code>array</code></td>
    <td>Account of the routing for the attempt the request ended on, one line per step, naming the step paths of the tree as the AI router project wrote them. Omitted when the request is read in a listing, or when the request was answered before any routing.</td>
</tr>
<tr>
    <td><CopyableCode code="deployment" /></td>
    <td><code>string</code></td>
    <td>Name of the deployment that served the request. Omitted when `outcome` is not `SERVED`.</td>
</tr>
<tr>
    <td><CopyableCode code="duration_ms" /></td>
    <td><code>integer</code></td>
    <td>Time from the request's arrival to the end of its answer, in milliseconds (wire: durationMs)</td>
</tr>
<tr>
    <td><CopyableCode code="error_code" /></td>
    <td><code>string</code></td>
    <td>Error code the AI router project answered the client with, in the OpenAI style, such as `request_refused` or `service_unavailable`. Omitted when the request was served or replied to. (wire: errorCode)</td>
</tr>
<tr>
    <td><CopyableCode code="model" /></td>
    <td><code>string</code></td>
    <td>Name the client put in the `model` field of the request, which is the router it asked for</td>
</tr>
<tr>
    <td><CopyableCode code="outcome" /></td>
    <td><code>string</code></td>
    <td>Where the request ended. `SERVED`: served by the deployment named in `deployment`. `REPLIED`: answered by the tree with a fixed message. `REFUSED`: refused by the tree. `REJECTED`: the AI router project answered an error before any attempt. `FAILED`: every attempt failed. (FAILED, REFUSED, REJECTED, REPLIED, SERVED)</td>
</tr>
<tr>
    <td><CopyableCode code="prompt_tokens" /></td>
    <td><code>integer</code></td>
    <td>Prompt tokens, summed over the attempts (wire: promptTokens)</td>
</tr>
<tr>
    <td><CopyableCode code="served_router" /></td>
    <td><code>string</code></td>
    <td>Name of the router whose routing served the request. It is the router asked for, or the router it handed the request to. (wire: servedRouter)</td>
</tr>
<tr>
    <td><CopyableCode code="started_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the AI router project received the request (wire: startedAt)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>integer</code></td>
    <td>HTTP status the AI router project answered the client with</td>
</tr>
<tr>
    <td><CopyableCode code="streamed" /></td>
    <td><code>boolean</code></td>
    <td>Whether the client asked for a streamed answer</td>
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
    <td><a href="#parameter-request_id"><code>request_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>One request with its upstream attempts, the answers its classifiers gave and `decision`, the routing's account of the attempt the request ended on. `decision` has one line per step, naming the tree's step paths. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a>, <a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-router_id"><code>router_id</code></a>, <a href="#parameter-since"><code>since</code></a>, <a href="#parameter-until"><code>until</code></a></td>
    <td>Lists the requests clients sent to the AI router project, newest first, received between `since` and `until`. `limit` bounds how many requests are read from the log. It defaults to 100, and is at most 1000. The pages split what was read. `routerId` keeps the requests asking for one router of the AI router project, by identifier. The log records the name clients called, so the filter matches the name the router holds now, and requests sent under an earlier name are left out. An identifier that names no router is refused. A listed request carries no attempts, classifiers or decision, and the content of the messages is never recorded. (Alpha version)</td>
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
<tr id="parameter-request_id">
    <td><CopyableCode code="request_id" /></td>
    <td><code>string</code></td>
    <td>Request ID (wire: requestId)</td>
</tr>
<tr id="parameter-router_project_id">
    <td><CopyableCode code="router_project_id" /></td>
    <td><code>string</code></td>
    <td>Router project ID (wire: routerProjectId)</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer</code></td>
    <td>Most requests read from the log, newest first. Requests still running count against it and are left out. Defaults to 100. At most 1000.</td>
</tr>
<tr id="parameter-router_id">
    <td><CopyableCode code="router_id" /></td>
    <td><code>string</code></td>
    <td>Identifier of the router whose requests are returned. It is matched on the name the router holds now. (wire: routerId)</td>
</tr>
<tr id="parameter-since">
    <td><CopyableCode code="since" /></td>
    <td><code>string (date-time)</code></td>
    <td>Only the requests received at or after this date</td>
</tr>
<tr id="parameter-until">
    <td><CopyableCode code="until" /></td>
    <td><code>string (date-time)</code></td>
    <td>Only the requests received before this date</td>
</tr>
<tr id="parameter-x_pagination_cursor">
    <td><CopyableCode code="x_pagination_cursor" /></td>
    <td><code>string</code></td>
    <td>Pagination cursor (wire: X-Pagination-Cursor)</td>
</tr>
<tr id="parameter-x_pagination_size">
    <td><CopyableCode code="x_pagination_size" /></td>
    <td><code>integer</code></td>
    <td>Pagination size (wire: X-Pagination-Size)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

One request with its upstream attempts, the answers its classifiers gave and `decision`, the routing's account of the attempt the request ended on. `decision` has one line per step, naming the tree's step paths. (Alpha version)

```sql
SELECT
id,
key_id,
key_name,
attempts,
classifiers,
completion_tokens,
cost,
currency_code,
decision,
deployment,
duration_ms,
error_code,
model,
outcome,
prompt_tokens,
served_router,
started_at,
status,
streamed
FROM ovh.public_cloud.ai_routers_requests
WHERE request_id = '{{ request_id }}' -- required
AND router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Lists the requests clients sent to the AI router project, newest first, received between `since` and `until`. `limit` bounds how many requests are read from the log. It defaults to 100, and is at most 1000. The pages split what was read. `routerId` keeps the requests asking for one router of the AI router project, by identifier. The log records the name clients called, so the filter matches the name the router holds now, and requests sent under an earlier name are left out. An identifier that names no router is refused. A listed request carries no attempts, classifiers or decision, and the content of the messages is never recorded. (Alpha version)

```sql
SELECT
id,
key_id,
key_name,
attempts,
classifiers,
completion_tokens,
cost,
currency_code,
decision,
deployment,
duration_ms,
error_code,
model,
outcome,
prompt_tokens,
served_router,
started_at,
status,
streamed
FROM ovh.public_cloud.ai_routers_requests
WHERE router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
AND x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
AND limit = '{{ limit }}'
AND router_id = '{{ router_id }}'
AND since = '{{ since }}'
AND until = '{{ until }}'
;
```
</TabItem>
</Tabs>
