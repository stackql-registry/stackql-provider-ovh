--- 
title: ai_routers_providers
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_routers_providers
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_routers_providers resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_routers_providers</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_routers_providers" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.ai_routers_providers" /></td></tr>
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
    <td>Unique identifier of the provider</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the provider</td>
</tr>
<tr>
    <td><CopyableCode code="deployments_count" /></td>
    <td><code>integer</code></td>
    <td>Number of deployments of the provider the AI router project may route to (wire: deploymentsCount)</td>
</tr>
<tr>
    <td><CopyableCode code="key" /></td>
    <td><code>object</code></td>
    <td>State of the AI router project's key for the provider</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A provider an AI router project may route to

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
    <td>Unique identifier of the provider</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the provider</td>
</tr>
<tr>
    <td><CopyableCode code="deployments_count" /></td>
    <td><code>integer</code></td>
    <td>Number of deployments of the provider the AI router project may route to (wire: deploymentsCount)</td>
</tr>
<tr>
    <td><CopyableCode code="key" /></td>
    <td><code>object</code></td>
    <td>State of the AI router project's key for the provider</td>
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
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>`key.bound` says whether the AI router project binds a key to the provider. `deploymentsCount` counts the deployments listed under `provider/&#123;providerId&#125;/deployment`. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Lists the providers the AI router project's routers may route to. A provider whose `key.required` is true serves the AI router project's traffic with the key bound to it, and none until one is bound. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete_key"><CopyableCode code="delete_key" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-providerId"><code>providerId</code></a>, <a href="#parameter-routerProjectId"><code>routerProjectId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Removes the key bound to the provider and answers the provider as it stands afterward. Refused with a conflict while a router or a classifier of the AI router project routes through the provider. To avoid the conflict, route them elsewhere or delete them first, or bind another key instead. Not found when no key is bound. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#update_key"><CopyableCode code="update_key" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-providerId"><code>providerId</code></a>, <a href="#parameter-routerProjectId"><code>routerProjectId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-value"><code>value</code></a></td>
    <td></td>
    <td>Stores the key the AI router project's traffic to the provider carries, such as the project's AI Endpoints access token, replacing the one bound before, then asks the provider to list its models with it. The answer is the check. `accepted` false means the provider refused the key, which is bound all the same so another can be bound in its place. The key is never returned. Refused with a bad request on a provider whose `key.required` is false. (Alpha version)</td>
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
<tr id="parameter-providerId">
    <td><CopyableCode code="providerId" /></td>
    <td><code>string</code></td>
    <td>Provider ID</td>
</tr>
<tr id="parameter-provider_id">
    <td><CopyableCode code="provider_id" /></td>
    <td><code>string</code></td>
    <td>Provider ID (wire: providerId)</td>
</tr>
<tr id="parameter-routerProjectId">
    <td><CopyableCode code="routerProjectId" /></td>
    <td><code>string</code></td>
    <td>Router project ID</td>
</tr>
<tr id="parameter-router_project_id">
    <td><CopyableCode code="router_project_id" /></td>
    <td><code>string</code></td>
    <td>Router project ID (wire: routerProjectId)</td>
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

`key.bound` says whether the AI router project binds a key to the provider. `deploymentsCount` counts the deployments listed under `provider/&#123;providerId&#125;/deployment`. (Alpha version)

```sql
SELECT
id,
name,
deployments_count,
key
FROM ovh.public_cloud.ai_routers_providers
WHERE provider_id = '{{ provider_id }}' -- required
AND router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Lists the providers the AI router project's routers may route to. A provider whose `key.required` is true serves the AI router project's traffic with the key bound to it, and none until one is bound. (Alpha version)

```sql
SELECT
id,
name,
deployments_count,
key
FROM ovh.public_cloud.ai_routers_providers
WHERE router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
AND x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="delete_key"
    values={[
        { label: 'delete_key', value: 'delete_key' },
        { label: 'update_key', value: 'update_key' }
    ]}
>
<TabItem value="delete_key">

Removes the key bound to the provider and answers the provider as it stands afterward. Refused with a conflict while a router or a classifier of the AI router project routes through the provider. To avoid the conflict, route them elsewhere or delete them first, or bind another key instead. Not found when no key is bound. (Alpha version)

```sql
EXEC ovh.public_cloud.ai_routers_providers.delete_key 
@providerId='{{ providerId }}' --required, 
@routerProjectId='{{ routerProjectId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="update_key">

Stores the key the AI router project's traffic to the provider carries, such as the project's AI Endpoints access token, replacing the one bound before, then asks the provider to list its models with it. The answer is the check. `accepted` false means the provider refused the key, which is bound all the same so another can be bound in its place. The key is never returned. Refused with a bad request on a provider whose `key.required` is false. (Alpha version)

```sql
EXEC ovh.public_cloud.ai_routers_providers.update_key 
@providerId='{{ providerId }}' --required, 
@routerProjectId='{{ routerProjectId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set 
@@json=
'{
"value": "{{ value }}"
}'
;
```
</TabItem>
</Tabs>
