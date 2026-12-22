--- 
title: lakehouse_roles
hide_title: false
hide_table_of_contents: false
keywords:
  - lakehouse_roles
  - public_cloud_analytics
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lakehouse_roles resource in the ovh public_cloud_analytics service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>lakehouse_roles</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="lakehouse_roles" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_analytics.lakehouse_roles" /></td></tr>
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
    <td>Unique identifier of the role</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the role. Send it back on update to make sure nobody changed the role in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the role was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the role, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the role, and its last failed task while the role is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the role. A change is accepted only in READY or ERROR. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. The predefined roles are always READY. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the role (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the role (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A named set of data privileges of a lakehouse, which you assign to users, service accounts and groups. A role is predefined, created with the lakehouse and never changed, or custom. Roles give data access only: management rights are granted in OVHcloud IAM.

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
    <td>Unique identifier of the role</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the role. Send it back on update to make sure nobody changed the role in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the role was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the role, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the role, and its last failed task while the role is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the role. A change is accepted only in READY or ERROR. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. The predefined roles are always READY. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the role (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the role (wire: updatedAt)</td>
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
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-role_id"><code>role_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Get a role of your lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Lists the six predefined roles first, then the custom roles. Every lakehouse holds the six predefined roles from its creation: LAKEHOUSE_ADMIN, USER_ADMIN, DATA_OWNER, DATA_EDITOR, DATA_VIEWER and METADATA_VIEWER. They cannot be changed or deleted, and are not counted in the role quota.&lt;br /&gt;&lt;br /&gt;Roles give data access only, through the Apache Iceberg catalog, the SQL engines and the storage of the lakehouse. The calls to this API are authorized by OVHcloud IAM, whatever the roles of the lakehouse.&lt;br /&gt;&lt;br /&gt;With the S3 key of one of its credentials, a user whose roles, its own or its groups', let it read the data of a catalog or schema can also list the object names, sizes and dates of the whole storage of the lakehouse, other catalogs included. It can read or change only the objects of the catalogs and schemas its roles reach. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Creates the custom role asynchronously. The response is the role in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the role, or read the role until its `resourceStatus` is READY or ERROR. A role gives nothing until it is assigned: see the role assignment routes.&lt;br /&gt;&lt;br /&gt;Each permission gives privileges on one target: the whole lakehouse (every catalog, including catalogs created later), one catalog and everything in it, or one schema of a catalog. A role holds at most 50 permissions, and at most one per target. The privileges of a permission must form a combination the region can enforce: every privilege requires BROWSE. INSERT, UPDATE and DELETE come together and require SELECT and ALTER. ALTER requires SELECT. DROP requires INSERT, UPDATE and DELETE. Any other combination is refused with a 400 that lists the missing privileges.&lt;br /&gt;&lt;br /&gt;The name is unique among the roles of the lakehouse, and the names of the predefined roles are reserved. The creation is refused with a 409 while the lakehouse, or a catalog or schema a permission targets, is being deleted. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-role_id"><code>role_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Replaces the role's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.RoleUpdateTargetSpec` exposes — `description` and `permissions` — so read the role first and restate every value you want to keep: a field left out of `targetSpec` is cleared, and `permissions` replaces the whole list of permissions, it is not merged with it. The permissions follow the rules of the creation.&lt;br /&gt;&lt;br /&gt;The create-only field `name` cannot be changed once the role exists. It is deliberately absent from the update model, and sending it is rejected with a 400. A predefined role cannot be changed: the update is refused with a 409.&lt;br /&gt;&lt;br /&gt;A permission whose catalog or schema was deleted (`targetState` TARGET_DELETED) can be sent back unchanged, so a body built from a read always succeeds. A new permission on a deleted catalog or schema is refused with a 404.&lt;br /&gt;&lt;br /&gt;When only the description changes, or when the role has no role assignment, the change is applied at once: the response is 200 with the role READY. When the permissions of an assigned role change, or when the role is in ERROR, the change is applied asynchronously: the response is 202 with the role UPDATING and the new task in `currentTasks`. The update is refused with a 409 while the role is CREATING, UPDATING or DELETING.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the role's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-role_id"><code>role_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Deletes the custom role asynchronously. The response is the role in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the role and every route under it, its tasks included, answer 404. Deleting a role also deletes its role assignments: the identities that held it lose the access it gave them.&lt;br /&gt;&lt;br /&gt;A predefined role cannot be deleted: the deletion is refused with a 409.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)</td>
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
<tr id="parameter-role_id">
    <td><CopyableCode code="role_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Role ID (wire: roleId)</td>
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

Get a role of your lakehouse (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_roles
WHERE lakehouse_id = '{{ lakehouse_id }}' -- required
AND role_id = '{{ role_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Lists the six predefined roles first, then the custom roles. Every lakehouse holds the six predefined roles from its creation: LAKEHOUSE_ADMIN, USER_ADMIN, DATA_OWNER, DATA_EDITOR, DATA_VIEWER and METADATA_VIEWER. They cannot be changed or deleted, and are not counted in the role quota.&lt;br /&gt;&lt;br /&gt;Roles give data access only, through the Apache Iceberg catalog, the SQL engines and the storage of the lakehouse. The calls to this API are authorized by OVHcloud IAM, whatever the roles of the lakehouse.&lt;br /&gt;&lt;br /&gt;With the S3 key of one of its credentials, a user whose roles, its own or its groups', let it read the data of a catalog or schema can also list the object names, sizes and dates of the whole storage of the lakehouse, other catalogs included. It can read or change only the objects of the catalogs and schemas its roles reach. (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_roles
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

Creates the custom role asynchronously. The response is the role in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the role, or read the role until its `resourceStatus` is READY or ERROR. A role gives nothing until it is assigned: see the role assignment routes.&lt;br /&gt;&lt;br /&gt;Each permission gives privileges on one target: the whole lakehouse (every catalog, including catalogs created later), one catalog and everything in it, or one schema of a catalog. A role holds at most 50 permissions, and at most one per target. The privileges of a permission must form a combination the region can enforce: every privilege requires BROWSE. INSERT, UPDATE and DELETE come together and require SELECT and ALTER. ALTER requires SELECT. DROP requires INSERT, UPDATE and DELETE. Any other combination is refused with a 400 that lists the missing privileges.&lt;br /&gt;&lt;br /&gt;The name is unique among the roles of the lakehouse, and the names of the predefined roles are reserved. The creation is refused with a 409 while the lakehouse, or a catalog or schema a permission targets, is being deleted. (Alpha version)

```sql
INSERT INTO ovh.public_cloud_analytics.lakehouse_roles (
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
- name: lakehouse_roles
  props:
    - name: lakehouse_id
      value: "{{ lakehouse_id }}"
      description: Required parameter for the lakehouse_roles resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the lakehouse_roles resource.
    - name: target_spec
      description: |
        Specification of the role to create
      value:
        description: "{{ description }}"
        name: "{{ name }}"
        permissions:
          - privileges: "{{ privileges }}"
            target:
              catalogId: "{{ catalogId }}"
              schemaId: "{{ schemaId }}"
              type: "{{ type }}"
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

Replaces the role's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.RoleUpdateTargetSpec` exposes — `description` and `permissions` — so read the role first and restate every value you want to keep: a field left out of `targetSpec` is cleared, and `permissions` replaces the whole list of permissions, it is not merged with it. The permissions follow the rules of the creation.&lt;br /&gt;&lt;br /&gt;The create-only field `name` cannot be changed once the role exists. It is deliberately absent from the update model, and sending it is rejected with a 400. A predefined role cannot be changed: the update is refused with a 409.&lt;br /&gt;&lt;br /&gt;A permission whose catalog or schema was deleted (`targetState` TARGET_DELETED) can be sent back unchanged, so a body built from a read always succeeds. A new permission on a deleted catalog or schema is refused with a 404.&lt;br /&gt;&lt;br /&gt;When only the description changes, or when the role has no role assignment, the change is applied at once: the response is 200 with the role READY. When the permissions of an assigned role change, or when the role is in ERROR, the change is applied asynchronously: the response is 202 with the role UPDATING and the new task in `currentTasks`. The update is refused with a 409 while the role is CREATING, UPDATING or DELETING.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the role's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)

```sql
REPLACE ovh.public_cloud_analytics.lakehouse_roles
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
lakehouse_id = '{{ lakehouse_id }}' --required
AND role_id = '{{ role_id }}' --required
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

Deletes the custom role asynchronously. The response is the role in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the role and every route under it, its tasks included, answer 404. Deleting a role also deletes its role assignments: the identities that held it lose the access it gave them.&lt;br /&gt;&lt;br /&gt;A predefined role cannot be deleted: the deletion is refused with a 409.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)

```sql
DELETE FROM ovh.public_cloud_analytics.lakehouse_roles
WHERE lakehouse_id = '{{ lakehouse_id }}' --required
AND role_id = '{{ role_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
