--- 
title: ai_routers_keys
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_routers_keys
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_routers_keys resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_routers_keys</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_routers_keys" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.ai_routers_keys" /></td></tr>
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
    <td>Unique identifier of the key</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification, to send back with an update so a concurrent change is not overwritten</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the key creation (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the key (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness of the key. A key is written synchronously, so it is always `READY`. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last target specification of the key (wire: targetSpec)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A client key of an AI router project, without its token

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
    <td>Unique identifier of the key</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification, to send back with an update so a concurrent change is not overwritten</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the key creation (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the key (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness of the key. A key is written synchronously, so it is always `READY`. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last target specification of the key (wire: targetSpec)</td>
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
    <td><a href="#parameter-key_id"><code>key_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Returns the key without its token. A revoked key is not found. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Lists the AI router project's client keys, without their tokens. Revoked keys are not listed. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Returns a bearer token that clients present to the AI router project. The token is returned once, here, and is never readable afterward. `targetSpec.allowedRouters` names the routers the key may call. `&#91;"*"&#93;`, standing alone, grants every router of the AI router project, including the ones added later. When `targetSpec.allowedRouters` is omitted or empty, the key calls no router until some are added. When `targetSpec.expiresAt` is omitted, the key does not expire. A name that another key of the AI router project already holds is refused with a conflict. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-key_id"><code>key_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Replaces the whole target specification of the key. A field the body leaves out is cleared, not kept. An omitted `targetSpec.expiresAt` removes the expiration date. The list in `targetSpec.allowedRouters` replaces the one currently set. `&#91;"*"&#93;` grants every router, and an empty list grants none. Send back the `checksum` from the latest read. The update is then refused with a conflict if the key changed since. When `checksum` is omitted, the last write wins. The token does not change. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-key_id"><code>key_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Revokes the key. From then on, the AI router project refuses its token with a 401 status. The key is no longer listed or readable. (Alpha version)</td>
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
<tr id="parameter-key_id">
    <td><CopyableCode code="key_id" /></td>
    <td><code>string</code></td>
    <td>Key ID (wire: keyId)</td>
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

Returns the key without its token. A revoked key is not found. (Alpha version)

```sql
SELECT
id,
checksum,
created_at,
current_state,
resource_status,
target_spec
FROM ovh.public_cloud.ai_routers_keys
WHERE key_id = '{{ key_id }}' -- required
AND router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Lists the AI router project's client keys, without their tokens. Revoked keys are not listed. (Alpha version)

```sql
SELECT
id,
checksum,
created_at,
current_state,
resource_status,
target_spec
FROM ovh.public_cloud.ai_routers_keys
WHERE router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
AND x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create"
    values={[
        { label: 'create', value: 'create' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create">

Returns a bearer token that clients present to the AI router project. The token is returned once, here, and is never readable afterward. `targetSpec.allowedRouters` names the routers the key may call. `["*"]`, standing alone, grants every router of the AI router project, including the ones added later. When `targetSpec.allowedRouters` is omitted or empty, the key calls no router until some are added. When `targetSpec.expiresAt` is omitted, the key does not expire. A name that another key of the AI router project already holds is refused with a conflict. (Alpha version)

```sql
INSERT INTO ovh.public_cloud.ai_routers_keys (
target_spec,
router_project_id,
project_id
)
SELECT 
'{{ target_spec }}' /* required */,
'{{ router_project_id }}',
'{{ project_id }}'
RETURNING
id,
checksum,
created_at,
current_state,
resource_status,
target_spec,
token
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ai_routers_keys
  props:
    - name: router_project_id
      value: "{{ router_project_id }}"
      description: Required parameter for the ai_routers_keys resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the ai_routers_keys resource.
    - name: target_spec
      description: |
        Target specification of the key
      value:
        allowedRouters:
          - "{{ allowedRouters }}"
        expiresAt: "{{ expiresAt }}"
        name: "{{ name }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="replace"
    values={[
        { label: 'replace', value: 'replace' }
    ]}
>
<TabItem value="replace">

Replaces the whole target specification of the key. A field the body leaves out is cleared, not kept. An omitted `targetSpec.expiresAt` removes the expiration date. The list in `targetSpec.allowedRouters` replaces the one currently set. `["*"]` grants every router, and an empty list grants none. Send back the `checksum` from the latest read. The update is then refused with a conflict if the key changed since. When `checksum` is omitted, the last write wins. The token does not change. (Alpha version)

```sql
REPLACE ovh.public_cloud.ai_routers_keys
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
key_id = '{{ key_id }}' --required
AND router_project_id = '{{ router_project_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
AND target_spec = '{{ target_spec }}' --required
RETURNING
id,
checksum,
created_at,
current_state,
resource_status,
target_spec;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete"
    values={[
        { label: 'delete', value: 'delete' }
    ]}
>
<TabItem value="delete">

Revokes the key. From then on, the AI router project refuses its token with a 401 status. The key is no longer listed or readable. (Alpha version)

```sql
DELETE FROM ovh.public_cloud.ai_routers_keys
WHERE key_id = '{{ key_id }}' --required
AND router_project_id = '{{ router_project_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
