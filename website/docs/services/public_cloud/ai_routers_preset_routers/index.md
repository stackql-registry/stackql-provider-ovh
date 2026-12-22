--- 
title: ai_routers_preset_routers
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_routers_preset_routers
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_routers_preset_routers resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_routers_preset_routers</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_routers_preset_routers" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.ai_routers_preset_routers" /></td></tr>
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
    <td>Unique identifier of the preset, which is its name</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the preset</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td>Purpose of the router. Omitted when the platform gives none.</td>
</tr>
<tr>
    <td><CopyableCode code="input_modalities" /></td>
    <td><code>array</code></td>
    <td>Modalities a request to the created router may carry (wire: inputModalities)</td>
</tr>
<tr>
    <td><CopyableCode code="output_modalities" /></td>
    <td><code>array</code></td>
    <td>Modalities the created router answers with (wire: outputModalities)</td>
</tr>
<tr>
    <td><CopyableCode code="request_kind" /></td>
    <td><code>string</code></td>
    <td>Kind of request the created router is reached with (CHAT, DECISION, EMBEDDINGS, IMAGE, SPEECH, TRANSCRIPTION) (wire: requestKind)</td>
</tr>
<tr>
    <td><CopyableCode code="router" /></td>
    <td><code>object</code></td>
    <td>Router to create from the preset. Send it as the `targetSpec` of a router creation. Change its `name` when the AI router project already has a router of that name.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A router that OVHcloud keeps ready. To use it, create a router of the AI router project with `router` as its target specification.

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
    <td>Unique identifier of the preset, which is its name</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the preset</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td>Purpose of the router. Omitted when the platform gives none.</td>
</tr>
<tr>
    <td><CopyableCode code="input_modalities" /></td>
    <td><code>array</code></td>
    <td>Modalities a request to the created router may carry (wire: inputModalities)</td>
</tr>
<tr>
    <td><CopyableCode code="output_modalities" /></td>
    <td><code>array</code></td>
    <td>Modalities the created router answers with (wire: outputModalities)</td>
</tr>
<tr>
    <td><CopyableCode code="request_kind" /></td>
    <td><code>string</code></td>
    <td>Kind of request the created router is reached with (CHAT, DECISION, EMBEDDINGS, IMAGE, SPEECH, TRANSCRIPTION) (wire: requestKind)</td>
</tr>
<tr>
    <td><CopyableCode code="router" /></td>
    <td><code>object</code></td>
    <td>Router to create from the preset. Send it as the `targetSpec` of a router creation. Change its `name` when the AI router project already has a router of that name.</td>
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
    <td><a href="#parameter-preset_id"><code>preset_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Returns the preset. `router` is the target specification to create a router with. `requestKind` and the modalities say what that router serves. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Lists the routers OVHcloud keeps ready. To use one, create a router of the AI router project with the preset's `router` as its `targetSpec`. Change `router.name` when the AI router project already has a router of that name. The created router belongs to the AI router project, and later changes to the preset do not reach it. The classifiers its tree reads are in `router.routing.classifiers`, so the classifiers of the AI router project do not change. (Alpha version)</td>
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
<tr id="parameter-preset_id">
    <td><CopyableCode code="preset_id" /></td>
    <td><code>string</code></td>
    <td>Preset ID (wire: presetId)</td>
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

Returns the preset. `router` is the target specification to create a router with. `requestKind` and the modalities say what that router serves. (Alpha version)

```sql
SELECT
id,
name,
description,
input_modalities,
output_modalities,
request_kind,
router
FROM ovh.public_cloud.ai_routers_preset_routers
WHERE preset_id = '{{ preset_id }}' -- required
AND router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Lists the routers OVHcloud keeps ready. To use one, create a router of the AI router project with the preset's `router` as its `targetSpec`. Change `router.name` when the AI router project already has a router of that name. The created router belongs to the AI router project, and later changes to the preset do not reach it. The classifiers its tree reads are in `router.routing.classifiers`, so the classifiers of the AI router project do not change. (Alpha version)

```sql
SELECT
id,
name,
description,
input_modalities,
output_modalities,
request_kind,
router
FROM ovh.public_cloud.ai_routers_preset_routers
WHERE router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
AND x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
;
```
</TabItem>
</Tabs>
