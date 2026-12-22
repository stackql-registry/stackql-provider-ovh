--- 
title: lakehouse_user_credentials
hide_title: false
hide_table_of_contents: false
keywords:
  - lakehouse_user_credentials
  - public_cloud_analytics
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lakehouse_user_credentials resource in the ovh public_cloud_analytics service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>lakehouse_user_credentials</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="lakehouse_user_credentials" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_analytics.lakehouse_user_credentials" /></td></tr>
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
    <td>Unique identifier of the credential</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the credential</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the credential was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the credential, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the credential. Always an empty array: a credential is created and revoked synchronously. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the credential. Always READY: a credential is created and revoked synchronously. Whether it still works is `currentState.status`. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Specification of the credential, as requested at creation and completed with the defaults (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the credential (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A credential of a lakehouse user: an OAuth2 client, with an S3 key when asked for, that acts with the rights of the roles of the user, until the credential expires or is revoked. Its secrets are returned once, at creation.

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
    <td>Unique identifier of the credential</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification of the credential</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the credential was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the credential, computed by the service (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Tasks in progress on the credential. Always an empty array: a credential is created and revoked synchronously. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness status of the credential. Always READY: a credential is created and revoked synchronously. Whether it still works is `currentState.status`. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Specification of the credential, as requested at creation and completed with the defaults (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last change to the credential (wire: updatedAt)</td>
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
    <td><a href="#parameter-credential_id"><code>credential_id</code></a>, <a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-user_id"><code>user_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Returns the credential without its secrets, which are returned only once, at creation. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-user_id"><code>user_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Returns the credentials of the user in every status, without their secrets. A REVOKED or EXPIRED credential stays listed for 30 days after its revocation or expiry, then is purged. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-user_id"><code>user_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Creates a credential and returns it with its secrets once, in this response: the client secret and the S3 secret key cannot be read again, so store them safely. The credential works for Apache Iceberg REST, SQL and S3, with the rights of the roles of the user, including those of its groups, until it expires or is revoked.&lt;br /&gt;&lt;br /&gt;A credential expires after the lifetime limit of the lakehouse by default, and at most: 90 days unless OVHcloud set another limit for the lakehouse. An `expiresAt` beyond the limit is refused with a 400 whose details give the limit, and one less than 10 minutes ahead too.&lt;br /&gt;&lt;br /&gt;With `targetSpec.neverExpires` set to true the credential has no expiry: its `expiresAt` is null and it works until you revoke it, so nothing ends a leaked one but a revocation. Setting both `neverExpires` and `expiresAt` is refused with a 400. When OVHcloud set another lifetime limit than 90 days for the lakehouse, a credential without expiry is refused with the same 400 as an expiry beyond the limit. The name defaults to `credential-&lt;yyyymmdd&gt;` of the creation day and need not be unique.&lt;br /&gt;&lt;br /&gt;The credential gets an S3 access key only when `targetSpec.s3Access` is true. Without one, `credentials.s3` is null. A user holds at most 3 ACTIVE credentials: one more is refused with a 409. The user must be READY: the creation is refused with a 409 otherwise. The creation is synchronous: it changes neither the target specification, nor the checksum, nor the status of the user, and records no task.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-credential_id"><code>credential_id</code></a>, <a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-user_id"><code>user_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Removes the record of a REVOKED or EXPIRED credential at once, before the purge that removes it 30 days after its revocation or expiry. The response is empty. The deletion is refused with a 409 while the credential is ACTIVE: revoke it first. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#revoke"><CopyableCode code="revoke" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-credentialId"><code>credentialId</code></a>, <a href="#parameter-lakehouseId"><code>lakehouseId</code></a>, <a href="#parameter-userId"><code>userId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Revokes the credential at once: the response is the credential REVOKED. Access through Apache Iceberg REST and SQL stops at once, including the tokens and sessions already open. The S3 key of the credential, if it has one, is deleted: OVHcloud Object Storage may keep accepting it for up to 30 minutes. To refuse S3 access within about 3 minutes, revoke every credential of the user. The other credentials of the user keep working. A revocation cannot be undone.&lt;br /&gt;&lt;br /&gt;The credential must be ACTIVE: the revocation is refused with a 409 otherwise. It records no task.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)</td>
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
<tr id="parameter-credentialId">
    <td><CopyableCode code="credentialId" /></td>
    <td><code>string (uuid)</code></td>
    <td>Credential ID</td>
</tr>
<tr id="parameter-credential_id">
    <td><CopyableCode code="credential_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Credential ID (wire: credentialId)</td>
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

Returns the credential without its secrets, which are returned only once, at creation. (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_user_credentials
WHERE credential_id = '{{ credential_id }}' -- required
AND lakehouse_id = '{{ lakehouse_id }}' -- required
AND user_id = '{{ user_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Returns the credentials of the user in every status, without their secrets. A REVOKED or EXPIRED credential stays listed for 30 days after its revocation or expiry, then is purged. (Alpha version)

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
FROM ovh.public_cloud_analytics.lakehouse_user_credentials
WHERE lakehouse_id = '{{ lakehouse_id }}' -- required
AND user_id = '{{ user_id }}' -- required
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

Creates a credential and returns it with its secrets once, in this response: the client secret and the S3 secret key cannot be read again, so store them safely. The credential works for Apache Iceberg REST, SQL and S3, with the rights of the roles of the user, including those of its groups, until it expires or is revoked.&lt;br /&gt;&lt;br /&gt;A credential expires after the lifetime limit of the lakehouse by default, and at most: 90 days unless OVHcloud set another limit for the lakehouse. An `expiresAt` beyond the limit is refused with a 400 whose details give the limit, and one less than 10 minutes ahead too.&lt;br /&gt;&lt;br /&gt;With `targetSpec.neverExpires` set to true the credential has no expiry: its `expiresAt` is null and it works until you revoke it, so nothing ends a leaked one but a revocation. Setting both `neverExpires` and `expiresAt` is refused with a 400. When OVHcloud set another lifetime limit than 90 days for the lakehouse, a credential without expiry is refused with the same 400 as an expiry beyond the limit. The name defaults to `credential-&lt;yyyymmdd&gt;` of the creation day and need not be unique.&lt;br /&gt;&lt;br /&gt;The credential gets an S3 access key only when `targetSpec.s3Access` is true. Without one, `credentials.s3` is null. A user holds at most 3 ACTIVE credentials: one more is refused with a 409. The user must be READY: the creation is refused with a 409 otherwise. The creation is synchronous: it changes neither the target specification, nor the checksum, nor the status of the user, and records no task.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)

```sql
INSERT INTO ovh.public_cloud_analytics.lakehouse_user_credentials (
target_spec,
lakehouse_id,
user_id,
project_id
)
SELECT 
'{{ target_spec }}' /* required */,
'{{ lakehouse_id }}',
'{{ user_id }}',
'{{ project_id }}'
RETURNING
id,
checksum,
created_at,
credentials,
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
- name: lakehouse_user_credentials
  props:
    - name: lakehouse_id
      value: "{{ lakehouse_id }}"
      description: Required parameter for the lakehouse_user_credentials resource.
    - name: user_id
      value: "{{ user_id }}"
      description: Required parameter for the lakehouse_user_credentials resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the lakehouse_user_credentials resource.
    - name: target_spec
      description: |
        Specification of the credential to create. Send an empty object to take every default.
      value:
        expiresAt: "{{ expiresAt }}"
        name: "{{ name }}"
        neverExpires: {{ neverExpires }}
        s3Access: {{ s3Access }}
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

Removes the record of a REVOKED or EXPIRED credential at once, before the purge that removes it 30 days after its revocation or expiry. The response is empty. The deletion is refused with a 409 while the credential is ACTIVE: revoke it first. (Alpha version)

```sql
DELETE FROM ovh.public_cloud_analytics.lakehouse_user_credentials
WHERE credential_id = '{{ credential_id }}' --required
AND lakehouse_id = '{{ lakehouse_id }}' --required
AND user_id = '{{ user_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="revoke"
    values={[
        { label: 'revoke', value: 'revoke' }
    ]}
>
<TabItem value="revoke">

Revokes the credential at once: the response is the credential REVOKED. Access through Apache Iceberg REST and SQL stops at once, including the tokens and sessions already open. The S3 key of the credential, if it has one, is deleted: OVHcloud Object Storage may keep accepting it for up to 30 minutes. To refuse S3 access within about 3 minutes, revoke every credential of the user. The other credentials of the user keep working. A revocation cannot be undone.&lt;br /&gt;&lt;br /&gt;The credential must be ACTIVE: the revocation is refused with a 409 otherwise. It records no task.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)

```sql
EXEC ovh.public_cloud_analytics.lakehouse_user_credentials.revoke 
@credentialId='{{ credentialId }}' --required, 
@lakehouseId='{{ lakehouseId }}' --required, 
@userId='{{ userId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
