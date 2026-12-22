--- 
title: lakehouse_users
hide_title: false
hide_table_of_contents: false
keywords:
  - lakehouse_users
  - public_cloud_analytics
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lakehouse_users resource in the ovh public_cloud_analytics service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>lakehouse_users</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="lakehouse_users" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_analytics.lakehouse_users" /></td></tr>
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
    <td>Unique identifier of the user</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the user. Send it back on update to make sure nobody changed the user in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the user was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the user, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the user, and its last failed task while the user is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the user. A change is accepted only in READY or ERROR, except after a refused deletion (ERROR with a `*_NOT_EMPTY` status reason code), where only a new deletion is accepted. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the user (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the user (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

An identity of a lakehouse: a person or a service account that signs in to the lakehouse with its own credentials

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
    <td>Unique identifier of the user</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the user. Send it back on update to make sure nobody changed the user in between.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the user was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the user, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the user, and its last failed task while the user is in ERROR. Always an array. Empty when there is none. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the user. A change is accepted only in READY or ERROR, except after a refused deletion (ERROR with a `*_NOT_EMPTY` status reason code), where only a new deletion is accepted. A deletion is also accepted in CREATING and UPDATING and replaces the change in progress. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last requested specification of the user (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the user (wire: updatedAt)</td>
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
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-user_id"><code>user_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Get a user of your lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>List the users of your lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Creates the user asynchronously. The response is the user in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the user, or read the user until its `resourceStatus` is READY or ERROR.&lt;br /&gt;&lt;br /&gt;The creation is refused with a 409 while the lakehouse is being deleted. Once the user is READY, create a credential to get its client secret, and an S3™* access key when you set `s3Access`.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-user_id"><code>user_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Replaces the user's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.UserUpdateTargetSpec` exposes — `description` — so read the user first and restate every value you want to keep: a field left out of `targetSpec` is cleared, not carried over from the stored specification.&lt;br /&gt;&lt;br /&gt;The create-only fields `name` and `type` cannot be changed once the user exists. They are deliberately absent from the update model, and sending one is rejected with a 400.&lt;br /&gt;&lt;br /&gt;On a READY user the change is applied at once: the response is 200 with the user READY. On a user in ERROR the change is applied asynchronously, even when the specification is unchanged, to bring the user out of ERROR: the response is 202 with the user UPDATING and the new task in `currentTasks`. The update is refused with a 409 while the user is CREATING, UPDATING or DELETING, and after a refused deletion, from which only a new deletion is accepted.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the user's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-user_id"><code>user_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Deletes the user asynchronously. The response is the user in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the user and every route under it, its tasks included, answer 404. Deleting a user also deletes its role assignments and its group memberships. The deletion is refused with a 409 when it would remove the last Lakehouse Admin assignment of the lakehouse: assign the Lakehouse Admin role to another identity first.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#credentials_reset"><CopyableCode code="credentials_reset" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-lakehouseId"><code>lakehouseId</code></a>, <a href="#parameter-userId"><code>userId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Deprecated, to be removed at the next breaking version of the API: create a credential and revoke credentials instead.&lt;br /&gt;&lt;br /&gt;Revokes every ACTIVE credential of the user, then creates one credential named `reset` that expires 90 days later, also when a revoked one had no expiry, and returns it once, in this response: the client secret and the S3 secret key cannot be read again, so store them safely. The revoked credentials stop working through Apache Iceberg REST and SQL at once, including the tokens and sessions already open. Their S3 keys are deleted and may keep working for up to 30 minutes. To stop S3 access within about 3 minutes, revoke the credentials of the user instead, then create a credential.&lt;br /&gt;&lt;br /&gt;The user must be READY: the reset is refused with a 409 otherwise. The reset is synchronous: it changes neither the target specification, nor the checksum, nor the status of the user, and records no task.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#credentials_revoke"><CopyableCode code="credentials_revoke" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-lakehouseId"><code>lakehouseId</code></a>, <a href="#parameter-userId"><code>userId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Revokes every ACTIVE credential of the user at once: the response lists the credentials revoked, empty when the user had none. Access through Apache Iceberg REST and SQL stops at once, including the tokens and sessions already open. The S3 key is refused within about 3 minutes. A revocation cannot be undone.&lt;br /&gt;&lt;br /&gt;The user keeps its roles and its group memberships, and may get new credentials at once. The revocation changes neither the target specification, nor the checksum, nor the status of the user, and records no task.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)</td>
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
<tr id="parameter-userId">
    <td><CopyableCode code="userId" /></td>
    <td><code>string (uuid)</code></td>
    <td>User ID</td>
</tr>
<tr id="parameter-user_id">
    <td><CopyableCode code="user_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>User ID (wire: userId)</td>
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

Get a user of your lakehouse (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_users
WHERE lakehouse_id = '{{ lakehouse_id }}' -- required
AND user_id = '{{ user_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

List the users of your lakehouse (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_users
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

Creates the user asynchronously. The response is the user in CREATING, with the creation task in `currentTasks`: follow it on the task routes of the user, or read the user until its `resourceStatus` is READY or ERROR.&lt;br /&gt;&lt;br /&gt;The creation is refused with a 409 while the lakehouse is being deleted. Once the user is READY, create a credential to get its client secret, and an S3™* access key when you set `s3Access`.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)

```sql
INSERT INTO ovh.public_cloud_analytics.lakehouse_users (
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
- name: lakehouse_users
  props:
    - name: lakehouse_id
      value: "{{ lakehouse_id }}"
      description: Required parameter for the lakehouse_users resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the lakehouse_users resource.
    - name: target_spec
      description: |
        Specification of the user to create
      value:
        description: "{{ description }}"
        name: "{{ name }}"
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

Replaces the user's target specification as a whole. The body carries the complete desired state of every field `publicCloud.lakehouse.UserUpdateTargetSpec` exposes — `description` — so read the user first and restate every value you want to keep: a field left out of `targetSpec` is cleared, not carried over from the stored specification.&lt;br /&gt;&lt;br /&gt;The create-only fields `name` and `type` cannot be changed once the user exists. They are deliberately absent from the update model, and sending one is rejected with a 400.&lt;br /&gt;&lt;br /&gt;On a READY user the change is applied at once: the response is 200 with the user READY. On a user in ERROR the change is applied asynchronously, even when the specification is unchanged, to bring the user out of ERROR: the response is 202 with the user UPDATING and the new task in `currentTasks`. The update is refused with a 409 while the user is CREATING, UPDATING or DELETING, and after a refused deletion, from which only a new deletion is accepted.&lt;br /&gt;&lt;br /&gt;The optional `checksum` guards against a lost update: when supplied it must match the user's current checksum or the request is rejected with a 409 checksum mismatch. Omitting it skips the check and forces the write (last-write-wins). (Alpha version)

```sql
REPLACE ovh.public_cloud_analytics.lakehouse_users
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
lakehouse_id = '{{ lakehouse_id }}' --required
AND user_id = '{{ user_id }}' --required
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

Deletes the user asynchronously. The response is the user in DELETING, with the deletion task in `currentTasks`. Once the deletion completes, the user and every route under it, its tasks included, answer 404. Deleting a user also deletes its role assignments and its group memberships. The deletion is refused with a 409 when it would remove the last Lakehouse Admin assignment of the lakehouse: assign the Lakehouse Admin role to another identity first.&lt;br /&gt;&lt;br /&gt;A deletion is accepted in READY and ERROR, and also in CREATING and UPDATING, where it replaces the change in progress. A new deletion while one is running is refused with a 409. (Alpha version)

```sql
DELETE FROM ovh.public_cloud_analytics.lakehouse_users
WHERE lakehouse_id = '{{ lakehouse_id }}' --required
AND user_id = '{{ user_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="credentials_reset"
    values={[
        { label: 'credentials_reset', value: 'credentials_reset' },
        { label: 'credentials_revoke', value: 'credentials_revoke' }
    ]}
>
<TabItem value="credentials_reset">

Deprecated, to be removed at the next breaking version of the API: create a credential and revoke credentials instead.&lt;br /&gt;&lt;br /&gt;Revokes every ACTIVE credential of the user, then creates one credential named `reset` that expires 90 days later, also when a revoked one had no expiry, and returns it once, in this response: the client secret and the S3 secret key cannot be read again, so store them safely. The revoked credentials stop working through Apache Iceberg REST and SQL at once, including the tokens and sessions already open. Their S3 keys are deleted and may keep working for up to 30 minutes. To stop S3 access within about 3 minutes, revoke the credentials of the user instead, then create a credential.&lt;br /&gt;&lt;br /&gt;The user must be READY: the reset is refused with a 409 otherwise. The reset is synchronous: it changes neither the target specification, nor the checksum, nor the status of the user, and records no task.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)

```sql
EXEC ovh.public_cloud_analytics.lakehouse_users.credentials_reset 
@lakehouseId='{{ lakehouseId }}' --required, 
@userId='{{ userId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="credentials_revoke">

Revokes every ACTIVE credential of the user at once: the response lists the credentials revoked, empty when the user had none. Access through Apache Iceberg REST and SQL stops at once, including the tokens and sessions already open. The S3 key is refused within about 3 minutes. A revocation cannot be undone.&lt;br /&gt;&lt;br /&gt;The user keeps its roles and its group memberships, and may get new credentials at once. The revocation changes neither the target specification, nor the checksum, nor the status of the user, and records no task.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)

```sql
EXEC ovh.public_cloud_analytics.lakehouse_users.credentials_revoke 
@lakehouseId='{{ lakehouseId }}' --required, 
@userId='{{ userId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
