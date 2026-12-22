--- 
title: lakehouse_role_assignments
hide_title: false
hide_table_of_contents: false
keywords:
  - lakehouse_role_assignments
  - public_cloud_analytics
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lakehouse_role_assignments resource in the ovh public_cloud_analytics service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>lakehouse_role_assignments</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="lakehouse_role_assignments" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_analytics.lakehouse_role_assignments" /></td></tr>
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
    <td>Unique identifier of the role assignment</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the role assignment, which never changes after creation</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the role assignment was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the role assignment, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the role assignment, and its last failed task while the role assignment is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the role assignment. The role assignment cannot be changed: delete it and create it again. A deletion is accepted in READY, ERROR and CREATING, and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the role assignment (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the role assignment (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A role held by a user, a service account or a group of a lakehouse, optionally within one catalog. A role assignment cannot be changed: delete it and assign the role again.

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
    <td>Unique identifier of the role assignment</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the role assignment, which never changes after creation</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the role assignment was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the role assignment, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the role assignment, and its last failed task while the role assignment is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the role assignment. The role assignment cannot be changed: delete it and create it again. A deletion is accepted in READY, ERROR and CREATING, and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the role assignment (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the role assignment (wire: updatedAt)</td>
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
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-role_assignment_id"><code>role_assignment_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Get a role assignment of your lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Lists every role assignment of the lakehouse, for every role and identity. To show the roles of one user, service account or group, or the identities holding one role, select the role assignments on `targetSpec.identity` or `targetSpec.roleId`. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Creates the role assignment asynchronously. The response is the role assignment in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the role assignment, or read the role assignment until its `resourceStatus` is READY or ERROR.&lt;br /&gt;&lt;br /&gt;The identity is a user, a service account or a group of the lakehouse, and `identity.type` must match it, or the creation is refused with a 400. A role assigned to a group applies to every member of the group. Without `scope`, the identity holds the role as it is defined. With a CATALOG scope, it holds the permissions of the role only within that catalog. The predefined roles LAKEHOUSE_ADMIN and USER_ADMIN cover the whole lakehouse and refuse a scope with a 400.&lt;br /&gt;&lt;br /&gt;The same role cannot be assigned twice to the same identity with the same scope. The creation is refused with a 409 while the lakehouse, the role, the identity or the scope catalog is being deleted, or while the same role assignment is still being removed. A role assignment cannot be changed after creation: delete it and assign the role again.&lt;br /&gt;&lt;br /&gt;Assigning a role gives data access: whoever may call this route can give any role of the lakehouse to any of its identities. Management rights, granted in OVHcloud IAM, are not affected. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-role_assignment_id"><code>role_assignment_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Deletes the role assignment asynchronously. The response is the role assignment in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the role assignment and every route under it, its tasks included, answer 404, and the identity no longer holds the role.&lt;br /&gt;&lt;br /&gt;The last Lakehouse Admin assignment of the lakehouse cannot be deleted: the deletion is refused with a 409 while it is the only role assignment of LAKEHOUSE_ADMIN that is not being deleted. Assign the Lakehouse Admin role to another identity first. The rule counts role assignments, not the people they reach: an assignment to an empty group counts.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)</td>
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
<tr id="parameter-role_assignment_id">
    <td><CopyableCode code="role_assignment_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Role assignment ID (wire: roleAssignmentId)</td>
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

Get a role assignment of your lakehouse (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_role_assignments
WHERE lakehouse_id = '{{ lakehouse_id }}' -- required
AND role_assignment_id = '{{ role_assignment_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Lists every role assignment of the lakehouse, for every role and identity. To show the roles of one user, service account or group, or the identities holding one role, select the role assignments on `targetSpec.identity` or `targetSpec.roleId`. (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_role_assignments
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

Creates the role assignment asynchronously. The response is the role assignment in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the role assignment, or read the role assignment until its `resourceStatus` is READY or ERROR.&lt;br /&gt;&lt;br /&gt;The identity is a user, a service account or a group of the lakehouse, and `identity.type` must match it, or the creation is refused with a 400. A role assigned to a group applies to every member of the group. Without `scope`, the identity holds the role as it is defined. With a CATALOG scope, it holds the permissions of the role only within that catalog. The predefined roles LAKEHOUSE_ADMIN and USER_ADMIN cover the whole lakehouse and refuse a scope with a 400.&lt;br /&gt;&lt;br /&gt;The same role cannot be assigned twice to the same identity with the same scope. The creation is refused with a 409 while the lakehouse, the role, the identity or the scope catalog is being deleted, or while the same role assignment is still being removed. A role assignment cannot be changed after creation: delete it and assign the role again.&lt;br /&gt;&lt;br /&gt;Assigning a role gives data access: whoever may call this route can give any role of the lakehouse to any of its identities. Management rights, granted in OVHcloud IAM, are not affected. (Alpha version)

```sql
INSERT INTO ovh.public_cloud_analytics.lakehouse_role_assignments (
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
- name: lakehouse_role_assignments
  props:
    - name: lakehouse_id
      value: "{{ lakehouse_id }}"
      description: Required parameter for the lakehouse_role_assignments resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the lakehouse_role_assignments resource.
    - name: target_spec
      description: |
        Specification of the role assignment to create
      value:
        identity:
          id: "{{ id }}"
          type: "{{ type }}"
        roleId: "{{ roleId }}"
        scope:
          catalogId: "{{ catalogId }}"
          type: "{{ type }}"
`}</CodeBlock>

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

Deletes the role assignment asynchronously. The response is the role assignment in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the role assignment and every route under it, its tasks included, answer 404, and the identity no longer holds the role.&lt;br /&gt;&lt;br /&gt;The last Lakehouse Admin assignment of the lakehouse cannot be deleted: the deletion is refused with a 409 while it is the only role assignment of LAKEHOUSE_ADMIN that is not being deleted. Assign the Lakehouse Admin role to another identity first. The rule counts role assignments, not the people they reach: an assignment to an empty group counts.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)

```sql
DELETE FROM ovh.public_cloud_analytics.lakehouse_role_assignments
WHERE lakehouse_id = '{{ lakehouse_id }}' --required
AND role_assignment_id = '{{ role_assignment_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
