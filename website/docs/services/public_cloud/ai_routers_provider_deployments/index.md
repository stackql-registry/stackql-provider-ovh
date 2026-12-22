--- 
title: ai_routers_provider_deployments
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_routers_provider_deployments
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_routers_provider_deployments resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_routers_provider_deployments</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_routers_provider_deployments" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.ai_routers_provider_deployments" /></td></tr>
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
    <td>Unique identifier of the deployment</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the deployment, which a router's routing names</td>
</tr>
<tr>
    <td><CopyableCode code="context_window" /></td>
    <td><code>integer</code></td>
    <td>Context window of the deployment in tokens. Omitted when the provider does not state it. (wire: contextWindow)</td>
</tr>
<tr>
    <td><CopyableCode code="input_modalities" /></td>
    <td><code>array</code></td>
    <td>What the deployment takes as input (wire: inputModalities)</td>
</tr>
<tr>
    <td><CopyableCode code="kind" /></td>
    <td><code>string</code></td>
    <td>What the deployment serves (CHAT, DECISION, EMBEDDINGS, IMAGE, SPEECH, TRANSCRIPTION)</td>
</tr>
<tr>
    <td><CopyableCode code="max_output" /></td>
    <td><code>integer</code></td>
    <td>Longest answer the deployment produces in tokens. Omitted when the provider does not state it. (wire: maxOutput)</td>
</tr>
<tr>
    <td><CopyableCode code="model" /></td>
    <td><code>string</code></td>
    <td>The model the provider serves under this deployment</td>
</tr>
<tr>
    <td><CopyableCode code="output_modalities" /></td>
    <td><code>array</code></td>
    <td>What the deployment produces (wire: outputModalities)</td>
</tr>
<tr>
    <td><CopyableCode code="pricing" /></td>
    <td><code>object</code></td>
    <td>Price list of the deployment. Omitted when the provider states none.</td>
</tr>
<tr>
    <td><CopyableCode code="tools_supported" /></td>
    <td><code>boolean</code></td>
    <td>Whether the deployment supports tool calls (wire: toolsSupported)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A deployment of a provider, which a router's routing may name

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
    <td>Unique identifier of the deployment</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the deployment, which a router's routing names</td>
</tr>
<tr>
    <td><CopyableCode code="context_window" /></td>
    <td><code>integer</code></td>
    <td>Context window of the deployment in tokens. Omitted when the provider does not state it. (wire: contextWindow)</td>
</tr>
<tr>
    <td><CopyableCode code="input_modalities" /></td>
    <td><code>array</code></td>
    <td>What the deployment takes as input (wire: inputModalities)</td>
</tr>
<tr>
    <td><CopyableCode code="kind" /></td>
    <td><code>string</code></td>
    <td>What the deployment serves (CHAT, DECISION, EMBEDDINGS, IMAGE, SPEECH, TRANSCRIPTION)</td>
</tr>
<tr>
    <td><CopyableCode code="max_output" /></td>
    <td><code>integer</code></td>
    <td>Longest answer the deployment produces in tokens. Omitted when the provider does not state it. (wire: maxOutput)</td>
</tr>
<tr>
    <td><CopyableCode code="model" /></td>
    <td><code>string</code></td>
    <td>The model the provider serves under this deployment</td>
</tr>
<tr>
    <td><CopyableCode code="output_modalities" /></td>
    <td><code>array</code></td>
    <td>What the deployment produces (wire: outputModalities)</td>
</tr>
<tr>
    <td><CopyableCode code="pricing" /></td>
    <td><code>object</code></td>
    <td>Price list of the deployment. Omitted when the provider states none.</td>
</tr>
<tr>
    <td><CopyableCode code="tools_supported" /></td>
    <td><code>boolean</code></td>
    <td>Whether the deployment supports tool calls (wire: toolsSupported)</td>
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
    <td><a href="#parameter-deployment_id"><code>deployment_id</code></a>, <a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>`pricing` holds the amount per `pricing.unit`, in `pricing.currencyCode`, of each priced component: `input` and `output` tokens, `cachedInput` and `reasoning` where the provider prices them. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Lists the deployments of the provider the AI router project's routers may route to. A deployment is what a router names as a destination. Each one comes with what it takes and produces, its context window and its price list. (Alpha version)</td>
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
<tr id="parameter-deployment_id">
    <td><CopyableCode code="deployment_id" /></td>
    <td><code>string</code></td>
    <td>Deployment ID (wire: deploymentId)</td>
</tr>
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
</tr>
<tr id="parameter-provider_id">
    <td><CopyableCode code="provider_id" /></td>
    <td><code>string</code></td>
    <td>Provider ID (wire: providerId)</td>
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

`pricing` holds the amount per `pricing.unit`, in `pricing.currencyCode`, of each priced component: `input` and `output` tokens, `cachedInput` and `reasoning` where the provider prices them. (Alpha version)

```sql
SELECT
id,
name,
context_window,
input_modalities,
kind,
max_output,
model,
output_modalities,
pricing,
tools_supported
FROM ovh.public_cloud.ai_routers_provider_deployments
WHERE deployment_id = '{{ deployment_id }}' -- required
AND provider_id = '{{ provider_id }}' -- required
AND router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Lists the deployments of the provider the AI router project's routers may route to. A deployment is what a router names as a destination. Each one comes with what it takes and produces, its context window and its price list. (Alpha version)

```sql
SELECT
id,
name,
context_window,
input_modalities,
kind,
max_output,
model,
output_modalities,
pricing,
tools_supported
FROM ovh.public_cloud.ai_routers_provider_deployments
WHERE provider_id = '{{ provider_id }}' -- required
AND router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
AND x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
;
```
</TabItem>
</Tabs>
