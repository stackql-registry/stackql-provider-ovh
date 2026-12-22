--- 
title: lakehouse_tags
hide_title: false
hide_table_of_contents: false
keywords:
  - lakehouse_tags
  - public_cloud_analytics
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lakehouse_tags resource in the ovh public_cloud_analytics service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>lakehouse_tags</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="lakehouse_tags" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_analytics.lakehouse_tags" /></td></tr>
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
    <td>Unique identifier of the tag</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the tag. Send it back on update to make sure nobody changed the tag in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the tag was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the tag, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the tag, and its last failed task while the tag is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the tag. A change is accepted only in READY or ERROR. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the tag (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the tag (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A tag definition of a lakehouse: a key, and the values it accepts, that can be applied to tables, views and columns from the data console. The tag definitions form the vocabulary of the lakehouse, shared by its catalogs. A tag is either predefined, created with the lakehouse, or custom, created by you. Applying a tag to an object is a change of the object's data, made with the data access of a user: this API never knows which objects carry a tag.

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
    <td>Unique identifier of the tag</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the tag. Send it back on update to make sure nobody changed the tag in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the tag was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the tag, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the tag, and its last failed task while the tag is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the tag. A change is accepted only in READY or ERROR. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the tag (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the tag (wire: updatedAt)</td>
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
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-tag_id"><code>tag_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Get a tag of your lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Lists the four predefined tags first, then the custom tags. Every lakehouse holds the four predefined tags from its creation: `pii` (personal data, by category), `sensitivity` (`low`, `medium` or `high`), `deprecated` (no value) and `domain` (any value). Their key and the objects they apply to cannot be changed, they cannot be deleted, and they are not counted in the tag quota. Their description and values can be changed.&lt;br /&gt;&lt;br /&gt;The tag definitions are the vocabulary of the lakehouse, shared by its catalogs. A tag is applied to a table, a view or a column from the data console, by a user allowed to change that object, and is stored in its Apache Iceberg metadata. This API manages the definitions only: it never knows which objects carry a tag. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Creates the custom tag asynchronously. The response is the tag in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the tag, or read the tag until its `resourceStatus` is READY or ERROR. Once READY, the tag can be applied from the data console to the kinds of object listed in `appliesTo`.&lt;br /&gt;&lt;br /&gt;The key is unique among the tags of the lakehouse: another tag with the same key is refused with a 409. The keys of the predefined tags are reserved: the creation is refused with a 409 that says so. With `allowedValues`, the tag can be applied only with one of them. With an empty list, with any value or with none. A lakehouse holds at most 50 custom tags.&lt;br /&gt;&lt;br /&gt;The creation is refused with a 409 while the lakehouse is being deleted. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-tag_id"><code>tag_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Replaces the tag's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.TagUpdateTargetSpec` exposes — `description`, `allowedValues` and `appliesTo` — so read the tag first and restate every value you want to keep: a field left out of `targetSpec` is cleared, and `allowedValues` and `appliesTo` replace the whole lists, they are not merged with them.&lt;br /&gt;&lt;br /&gt;The create-only field `key` cannot be changed once the tag exists. It is deliberately absent from the update model, and sending it is rejected with a 400. On a predefined tag, the description and the values can be changed but `appliesTo` cannot: a different list is rejected with a 400.&lt;br /&gt;&lt;br /&gt;Removing a value, or a kind of object from `appliesTo`, does not change the objects that carry the tag: the data console shows it on them as an unmanaged tag.&lt;br /&gt;&lt;br /&gt;The change is applied asynchronously: the response is 202 with the tag UPDATING and the new task in `currentTasks`. The update is refused with a 409 while the tag is CREATING, UPDATING or DELETING.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the tag's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-tag_id"><code>tag_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Deletes the custom tag asynchronously. The response is the tag in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the tag and every route under it, its tasks included, answer 404.&lt;br /&gt;&lt;br /&gt;A tag can be deleted while tables, views or columns carry it. They are not changed: the tag stays in their Apache Iceberg metadata and the data console shows it as an unmanaged tag, which can be removed but not applied again. The data console shows how many objects carry a tag before you delete it.&lt;br /&gt;&lt;br /&gt;A predefined tag cannot be deleted: the deletion is refused with a 409.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)</td>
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
<tr id="parameter-tag_id">
    <td><CopyableCode code="tag_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Tag ID (wire: tagId)</td>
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

Get a tag of your lakehouse (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_tags
WHERE lakehouse_id = '{{ lakehouse_id }}' -- required
AND tag_id = '{{ tag_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Lists the four predefined tags first, then the custom tags. Every lakehouse holds the four predefined tags from its creation: `pii` (personal data, by category), `sensitivity` (`low`, `medium` or `high`), `deprecated` (no value) and `domain` (any value). Their key and the objects they apply to cannot be changed, they cannot be deleted, and they are not counted in the tag quota. Their description and values can be changed.&lt;br /&gt;&lt;br /&gt;The tag definitions are the vocabulary of the lakehouse, shared by its catalogs. A tag is applied to a table, a view or a column from the data console, by a user allowed to change that object, and is stored in its Apache Iceberg metadata. This API manages the definitions only: it never knows which objects carry a tag. (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_tags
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

Creates the custom tag asynchronously. The response is the tag in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the tag, or read the tag until its `resourceStatus` is READY or ERROR. Once READY, the tag can be applied from the data console to the kinds of object listed in `appliesTo`.&lt;br /&gt;&lt;br /&gt;The key is unique among the tags of the lakehouse: another tag with the same key is refused with a 409. The keys of the predefined tags are reserved: the creation is refused with a 409 that says so. With `allowedValues`, the tag can be applied only with one of them. With an empty list, with any value or with none. A lakehouse holds at most 50 custom tags.&lt;br /&gt;&lt;br /&gt;The creation is refused with a 409 while the lakehouse is being deleted. (Alpha version)

```sql
INSERT INTO ovh.public_cloud_analytics.lakehouse_tags (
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
- name: lakehouse_tags
  props:
    - name: lakehouse_id
      value: "{{ lakehouse_id }}"
      description: Required parameter for the lakehouse_tags resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the lakehouse_tags resource.
    - name: target_spec
      description: |
        Specification of the tag to create
      value:
        allowedValues:
          - "{{ allowedValues }}"
        appliesTo:
          - "{{ appliesTo }}"
        description: "{{ description }}"
        key: "{{ key }}"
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

Replaces the tag's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.TagUpdateTargetSpec` exposes — `description`, `allowedValues` and `appliesTo` — so read the tag first and restate every value you want to keep: a field left out of `targetSpec` is cleared, and `allowedValues` and `appliesTo` replace the whole lists, they are not merged with them.&lt;br /&gt;&lt;br /&gt;The create-only field `key` cannot be changed once the tag exists. It is deliberately absent from the update model, and sending it is rejected with a 400. On a predefined tag, the description and the values can be changed but `appliesTo` cannot: a different list is rejected with a 400.&lt;br /&gt;&lt;br /&gt;Removing a value, or a kind of object from `appliesTo`, does not change the objects that carry the tag: the data console shows it on them as an unmanaged tag.&lt;br /&gt;&lt;br /&gt;The change is applied asynchronously: the response is 202 with the tag UPDATING and the new task in `currentTasks`. The update is refused with a 409 while the tag is CREATING, UPDATING or DELETING.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the tag's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)

```sql
REPLACE ovh.public_cloud_analytics.lakehouse_tags
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
lakehouse_id = '{{ lakehouse_id }}' --required
AND tag_id = '{{ tag_id }}' --required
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

Deletes the custom tag asynchronously. The response is the tag in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the tag and every route under it, its tasks included, answer 404.&lt;br /&gt;&lt;br /&gt;A tag can be deleted while tables, views or columns carry it. They are not changed: the tag stays in their Apache Iceberg metadata and the data console shows it as an unmanaged tag, which can be removed but not applied again. The data console shows how many objects carry a tag before you delete it.&lt;br /&gt;&lt;br /&gt;A predefined tag cannot be deleted: the deletion is refused with a 409.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)

```sql
DELETE FROM ovh.public_cloud_analytics.lakehouse_tags
WHERE lakehouse_id = '{{ lakehouse_id }}' --required
AND tag_id = '{{ tag_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
