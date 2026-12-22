--- 
title: lakehouse_compute_pools
hide_title: false
hide_table_of_contents: false
keywords:
  - lakehouse_compute_pools
  - public_cloud_analytics
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lakehouse_compute_pools resource in the ovh public_cloud_analytics service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>lakehouse_compute_pools</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="lakehouse_compute_pools" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_analytics.lakehouse_compute_pools" /></td></tr>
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
    <td><code>string (uuid)</code></td>
    <td>Unique identifier of the Compute Pool</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the Compute Pool. Send it back on update to make sure nobody changed the Compute Pool in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the Compute Pool was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the Compute Pool, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the Compute Pool, and its last failed task while the Compute Pool is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the Compute Pool. A change is accepted only in READY or ERROR, except after a refused deletion (ERROR with a `*_NOT_EMPTY` status reason code), where only a new deletion is accepted. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the Compute Pool (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the Compute Pool (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A Compute Pool of a lakehouse: the SQL compute that runs your queries, either on the shared regional engine or on a DEDICATED engine reserved for the lakehouse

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
    <td><code>string (uuid)</code></td>
    <td>Unique identifier of the Compute Pool</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the Compute Pool. Send it back on update to make sure nobody changed the Compute Pool in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the Compute Pool was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the Compute Pool, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the Compute Pool, and its last failed task while the Compute Pool is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the Compute Pool. A change is accepted only in READY or ERROR, except after a refused deletion (ERROR with a `*_NOT_EMPTY` status reason code), where only a new deletion is accepted. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the Compute Pool (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the Compute Pool (wire: updatedAt)</td>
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
    <td><a href="#parameter-compute_pool_id"><code>compute_pool_id</code></a>, <a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Get a Compute Pool of your lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>List the Compute Pools of your lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Creates the Compute Pool asynchronously. The response is the Compute Pool in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the Compute Pool, or read the Compute Pool until its `resourceStatus` is READY or ERROR.&lt;br /&gt;&lt;br /&gt;A SHARED pool runs your queries on the regional engine. A DEDICATED pool runs them on an engine reserved for the lakehouse, sized by `size`, `minWorkers` and `maxWorkers`. A lakehouse has at most one DEDICATED Compute Pool. The creation is refused with a 409 while the lakehouse is being deleted. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-compute_pool_id"><code>compute_pool_id</code></a>, <a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Replaces the Compute Pool's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.ComputePoolUpdateTargetSpec` exposes — `description`, `idleSuspendMinutes`, `maxWorkers`, `minWorkers`, `size` and `tier` — so read the Compute Pool first and restate every value you want to keep: a field left out of `targetSpec` is cleared, not carried over from the stored specification. For a DEDICATED pool, a shape field left out is reset to its default: `size` XS, `minWorkers` 1, `maxWorkers` equal to `minWorkers`, `idleSuspendMinutes` 15.&lt;br /&gt;&lt;br /&gt;The create-only fields `name` and `faultTolerant` cannot be changed once the Compute Pool exists. They are absent from the update model, and sending either is rejected with a 400. An update keeps the `faultTolerant` set at creation. A pool that an update switches to `DEDICATED` runs without fault tolerance.&lt;br /&gt;&lt;br /&gt;When only `description` changes on a READY pool, the change is applied at once: the response is 200 with the pool READY. When `tier` or the resolved shape changes, or when the pool is in ERROR, the change is applied asynchronously: the response is 202 with the pool UPDATING and the new task in `currentTasks`. The update is refused with a 409 while a task of the pool is in progress or the pool is DELETING. A lakehouse has at most one DEDICATED Compute Pool.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the Compute Pool's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-compute_pool_id"><code>compute_pool_id</code></a>, <a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Deletes the Compute Pool asynchronously. The response is the Compute Pool in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the Compute Pool and every route under it, its tasks included, answer 404.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#resume"><CopyableCode code="resume" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-computePoolId"><code>computePoolId</code></a>, <a href="#parameter-lakehouseId"><code>lakehouseId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Resumes a suspended DEDICATED Compute Pool at once, without a task: the response is the pool with its new `currentState.state`, STARTING until its engine serves again.&lt;br /&gt;&lt;br /&gt;The pool must be DEDICATED, READY and in a run state that allows the action: the action is refused with a 400 on a SHARED pool and with a 409 otherwise. It changes neither the target specification, nor the checksum, nor the status of the pool, and records no task. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#suspend"><CopyableCode code="suspend" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-computePoolId"><code>computePoolId</code></a>, <a href="#parameter-lakehouseId"><code>lakehouseId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Suspends a DEDICATED Compute Pool at once, without a task: the response is the pool with `currentState.state` SUSPENDED. A suspended pool stays READY and usable: the next query resumes it.&lt;br /&gt;&lt;br /&gt;The pool must be DEDICATED, READY and in a run state that allows the action: the action is refused with a 400 on a SHARED pool and with a 409 otherwise. It changes neither the target specification, nor the checksum, nor the status of the pool, and records no task. (Alpha version)</td>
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
<tr id="parameter-computePoolId">
    <td><CopyableCode code="computePoolId" /></td>
    <td><code>string (uuid)</code></td>
    <td>Compute pool ID</td>
</tr>
<tr id="parameter-compute_pool_id">
    <td><CopyableCode code="compute_pool_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Compute pool ID (wire: computePoolId)</td>
</tr>
<tr id="parameter-lakehouseId">
    <td><CopyableCode code="lakehouseId" /></td>
    <td><code>string (uuid)</code></td>
    <td>Lakehouse ID</td>
</tr>
<tr id="parameter-lakehouse_id">
    <td><CopyableCode code="lakehouse_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Lakehouse ID (wire: lakehouseId)</td>
</tr>
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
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

Get a Compute Pool of your lakehouse (Alpha version)

```sql
SELECT
id,
checksum,
created_at,
current_state,
current_tasks,
resource_status,
target_spec,
updated_at
FROM ovh.public_cloud_analytics.lakehouse_compute_pools
WHERE compute_pool_id = '{{ compute_pool_id }}' -- required
AND lakehouse_id = '{{ lakehouse_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

List the Compute Pools of your lakehouse (Alpha version)

```sql
SELECT
id,
checksum,
created_at,
current_state,
current_tasks,
resource_status,
target_spec,
updated_at
FROM ovh.public_cloud_analytics.lakehouse_compute_pools
WHERE lakehouse_id = '{{ lakehouse_id }}' -- required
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

Creates the Compute Pool asynchronously. The response is the Compute Pool in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the Compute Pool, or read the Compute Pool until its `resourceStatus` is READY or ERROR.&lt;br /&gt;&lt;br /&gt;A SHARED pool runs your queries on the regional engine. A DEDICATED pool runs them on an engine reserved for the lakehouse, sized by `size`, `minWorkers` and `maxWorkers`. A lakehouse has at most one DEDICATED Compute Pool. The creation is refused with a 409 while the lakehouse is being deleted. (Alpha version)

```sql
INSERT INTO ovh.public_cloud_analytics.lakehouse_compute_pools (
target_spec,
lakehouse_id,
project_id
)
SELECT 
'{{ target_spec }}' /* required */,
'{{ lakehouse_id }}',
'{{ project_id }}'
RETURNING
id,
checksum,
created_at,
current_state,
current_tasks,
resource_status,
target_spec,
updated_at
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: lakehouse_compute_pools
  props:
    - name: lakehouse_id
      value: "{{ lakehouse_id }}"
      description: Required parameter for the lakehouse_compute_pools resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the lakehouse_compute_pools resource.
    - name: target_spec
      description: |
        Specification of the Compute Pool to create
      value:
        description: "{{ description }}"
        faultTolerant: {{ faultTolerant }}
        idleSuspendMinutes: {{ idleSuspendMinutes }}
        maxWorkers: {{ maxWorkers }}
        minWorkers: {{ minWorkers }}
        name: "{{ name }}"
        size: "{{ size }}"
        tier: "{{ tier }}"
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

Replaces the Compute Pool's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.ComputePoolUpdateTargetSpec` exposes — `description`, `idleSuspendMinutes`, `maxWorkers`, `minWorkers`, `size` and `tier` — so read the Compute Pool first and restate every value you want to keep: a field left out of `targetSpec` is cleared, not carried over from the stored specification. For a DEDICATED pool, a shape field left out is reset to its default: `size` XS, `minWorkers` 1, `maxWorkers` equal to `minWorkers`, `idleSuspendMinutes` 15.&lt;br /&gt;&lt;br /&gt;The create-only fields `name` and `faultTolerant` cannot be changed once the Compute Pool exists. They are absent from the update model, and sending either is rejected with a 400. An update keeps the `faultTolerant` set at creation. A pool that an update switches to `DEDICATED` runs without fault tolerance.&lt;br /&gt;&lt;br /&gt;When only `description` changes on a READY pool, the change is applied at once: the response is 200 with the pool READY. When `tier` or the resolved shape changes, or when the pool is in ERROR, the change is applied asynchronously: the response is 202 with the pool UPDATING and the new task in `currentTasks`. The update is refused with a 409 while a task of the pool is in progress or the pool is DELETING. A lakehouse has at most one DEDICATED Compute Pool.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the Compute Pool's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)

```sql
REPLACE ovh.public_cloud_analytics.lakehouse_compute_pools
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
compute_pool_id = '{{ compute_pool_id }}' --required
AND lakehouse_id = '{{ lakehouse_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
AND target_spec = '{{ target_spec }}' --required
RETURNING
id,
checksum,
created_at,
current_state,
current_tasks,
resource_status,
target_spec,
updated_at;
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

Deletes the Compute Pool asynchronously. The response is the Compute Pool in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the Compute Pool and every route under it, its tasks included, answer 404.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)

```sql
DELETE FROM ovh.public_cloud_analytics.lakehouse_compute_pools
WHERE compute_pool_id = '{{ compute_pool_id }}' --required
AND lakehouse_id = '{{ lakehouse_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="resume"
    values={[
        { label: 'resume', value: 'resume' },
        { label: 'suspend', value: 'suspend' }
    ]}
>
<TabItem value="resume">

Resumes a suspended DEDICATED Compute Pool at once, without a task: the response is the pool with its new `currentState.state`, STARTING until its engine serves again.&lt;br /&gt;&lt;br /&gt;The pool must be DEDICATED, READY and in a run state that allows the action: the action is refused with a 400 on a SHARED pool and with a 409 otherwise. It changes neither the target specification, nor the checksum, nor the status of the pool, and records no task. (Alpha version)

```sql
EXEC ovh.public_cloud_analytics.lakehouse_compute_pools.resume 
@computePoolId='{{ computePoolId }}' --required, 
@lakehouseId='{{ lakehouseId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="suspend">

Suspends a DEDICATED Compute Pool at once, without a task: the response is the pool with `currentState.state` SUSPENDED. A suspended pool stays READY and usable: the next query resumes it.&lt;br /&gt;&lt;br /&gt;The pool must be DEDICATED, READY and in a run state that allows the action: the action is refused with a 400 on a SHARED pool and with a 409 otherwise. It changes neither the target specification, nor the checksum, nor the status of the pool, and records no task. (Alpha version)

```sql
EXEC ovh.public_cloud_analytics.lakehouse_compute_pools.suspend 
@computePoolId='{{ computePoolId }}' --required, 
@lakehouseId='{{ lakehouseId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
