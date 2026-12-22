--- 
title: lakehouse_catalogs
hide_title: false
hide_table_of_contents: false
keywords:
  - lakehouse_catalogs
  - public_cloud_analytics
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lakehouse_catalogs resource in the ovh public_cloud_analytics service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>lakehouse_catalogs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="lakehouse_catalogs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_analytics.lakehouse_catalogs" /></td></tr>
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
    <td>Unique identifier of the catalog</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the catalog. Send it back on update to make sure nobody changed the catalog in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the catalog was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the catalog, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the catalog, and its last failed task while the catalog is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the catalog. A change is accepted only in READY or ERROR, except after a refused deletion (ERROR with a `*_NOT_EMPTY` status reason code), where only a new deletion is accepted. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the catalog (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the catalog (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A catalog of a lakehouse: a named set of schemas that Apache Iceberg and SQL clients address by name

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
    <td>Unique identifier of the catalog</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the catalog. Send it back on update to make sure nobody changed the catalog in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the catalog was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the catalog, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the catalog, and its last failed task while the catalog is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the catalog. A change is accepted only in READY or ERROR, except after a refused deletion (ERROR with a `*_NOT_EMPTY` status reason code), where only a new deletion is accepted. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the catalog (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the catalog (wire: updatedAt)</td>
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
    <td><a href="#parameter-catalog_id"><code>catalog_id</code></a>, <a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Get a catalog of your lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>List the catalogs of your lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Creates the catalog asynchronously. The response is the catalog in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the catalog, or read the catalog until its `resourceStatus` is READY or ERROR.&lt;br /&gt;&lt;br /&gt;The creation is refused with a 409 while the lakehouse is being deleted. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-catalog_id"><code>catalog_id</code></a>, <a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Replaces the catalog's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.CatalogUpdateTargetSpec` exposes — `description` — so read the catalog first and restate every value you want to keep: a field left out of `targetSpec` is cleared, not carried over from the stored specification.&lt;br /&gt;&lt;br /&gt;The create-only field `name` cannot be changed once the catalog exists. It is deliberately absent from the update model, and sending it is rejected with a 400.&lt;br /&gt;&lt;br /&gt;On a READY catalog the change is applied at once: the response is 200 with the catalog READY. On a catalog in ERROR the change is applied asynchronously, even when the specification is unchanged, to bring the catalog out of ERROR: the response is 202 with the catalog UPDATING and the new task in `currentTasks`. The update is refused with a 409 while the catalog is CREATING, UPDATING or DELETING, and after a refused deletion, from which only a new deletion is accepted.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the catalog's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-catalog_id"><code>catalog_id</code></a>, <a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-force"><code>force</code></a></td>
    <td>Deletes the catalog asynchronously. The response is the catalog in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the catalog and every route under it, its tasks included, answer 404. Deleting a catalog also deletes its schemas, and the role assignments scoped to the catalog. A role permission that targets the catalog or one of its schemas is kept, with the `targetState` TARGET_DELETED, and gives nothing.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409, except a deletion with `force` set to true on a running deletion that keeps the data, which escalates it.&lt;br /&gt;&lt;br /&gt;Without `force`, the deletion keeps the data and is refused while the catalog still holds data. The refusal shows asynchronously as the catalog in ERROR, with the status reason code `CATALOG_NOT_EMPTY` and the failed task in `currentTasks`. From that state only a new deletion is accepted, typically with `force` set to true. With `force` set to true, the tables, views and data the catalog holds are deleted too. (Alpha version)</td>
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
<tr id="parameter-catalog_id">
    <td><CopyableCode code="catalog_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Catalog ID (wire: catalogId)</td>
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
<tr id="parameter-force">
    <td><CopyableCode code="force" /></td>
    <td><code>boolean</code></td>
    <td>Also delete the tables, views and data it holds. Without it, the deletion is refused while data remains.</td>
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

Get a catalog of your lakehouse (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_catalogs
WHERE catalog_id = '{{ catalog_id }}' -- required
AND lakehouse_id = '{{ lakehouse_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

List the catalogs of your lakehouse (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_catalogs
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

Creates the catalog asynchronously. The response is the catalog in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the catalog, or read the catalog until its `resourceStatus` is READY or ERROR.&lt;br /&gt;&lt;br /&gt;The creation is refused with a 409 while the lakehouse is being deleted. (Alpha version)

```sql
INSERT INTO ovh.public_cloud_analytics.lakehouse_catalogs (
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
- name: lakehouse_catalogs
  props:
    - name: lakehouse_id
      value: "{{ lakehouse_id }}"
      description: Required parameter for the lakehouse_catalogs resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the lakehouse_catalogs resource.
    - name: target_spec
      description: |
        Specification of the catalog to create
      value:
        description: "{{ description }}"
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

Replaces the catalog's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.CatalogUpdateTargetSpec` exposes — `description` — so read the catalog first and restate every value you want to keep: a field left out of `targetSpec` is cleared, not carried over from the stored specification.&lt;br /&gt;&lt;br /&gt;The create-only field `name` cannot be changed once the catalog exists. It is deliberately absent from the update model, and sending it is rejected with a 400.&lt;br /&gt;&lt;br /&gt;On a READY catalog the change is applied at once: the response is 200 with the catalog READY. On a catalog in ERROR the change is applied asynchronously, even when the specification is unchanged, to bring the catalog out of ERROR: the response is 202 with the catalog UPDATING and the new task in `currentTasks`. The update is refused with a 409 while the catalog is CREATING, UPDATING or DELETING, and after a refused deletion, from which only a new deletion is accepted.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the catalog's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)

```sql
REPLACE ovh.public_cloud_analytics.lakehouse_catalogs
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
catalog_id = '{{ catalog_id }}' --required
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

Deletes the catalog asynchronously. The response is the catalog in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the catalog and every route under it, its tasks included, answer 404. Deleting a catalog also deletes its schemas, and the role assignments scoped to the catalog. A role permission that targets the catalog or one of its schemas is kept, with the `targetState` TARGET_DELETED, and gives nothing.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409, except a deletion with `force` set to true on a running deletion that keeps the data, which escalates it.&lt;br /&gt;&lt;br /&gt;Without `force`, the deletion keeps the data and is refused while the catalog still holds data. The refusal shows asynchronously as the catalog in ERROR, with the status reason code `CATALOG_NOT_EMPTY` and the failed task in `currentTasks`. From that state only a new deletion is accepted, typically with `force` set to true. With `force` set to true, the tables, views and data the catalog holds are deleted too. (Alpha version)

```sql
DELETE FROM ovh.public_cloud_analytics.lakehouse_catalogs
WHERE catalog_id = '{{ catalog_id }}' --required
AND lakehouse_id = '{{ lakehouse_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
AND force = '{{ force }}'
;
```
</TabItem>
</Tabs>
