--- 
title: managed_registries
hide_title: false
hide_table_of_contents: false
keywords:
  - managed_registries
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the managed_registries resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>managed_registries</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="managed_registries" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.managed_registries" /></td></tr>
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
    <td>Unique identifier of the registry</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Checksum. Hash of the current `targetSpec`. Send it back in `PUT .../managedRegistry/&#123;managedRegistryId&#125;` to detect concurrent updates. Changes on every `targetSpec` update.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Creation date of the registry (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state. Configuration applied to the registry. Reported by the service. See RegistryCurrentState. (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Current tasks. Asynchronous tasks running on the registry. Empty or null when none is running. Follow `link` to get a task. Reported by the service. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Resource status. Readiness of the registry. A new `targetSpec` is accepted only when it is `READY`. Reported by the service. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Target specification. Last configuration requested for the registry. Mutable through `PUT .../managedRegistry/&#123;managedRegistryId&#125;`. See RegistryTargetSpec. (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last update of the registry (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Managed Private Registry service. Harbor-based container registry. `targetSpec` holds the requested configuration and `currentState` the applied one. They differ while a task is running.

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
    <td>Unique identifier of the registry</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Checksum. Hash of the current `targetSpec`. Send it back in `PUT .../managedRegistry/&#123;managedRegistryId&#125;` to detect concurrent updates. Changes on every `targetSpec` update.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Creation date of the registry (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state. Configuration applied to the registry. Reported by the service. See RegistryCurrentState. (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Current tasks. Asynchronous tasks running on the registry. Empty or null when none is running. Follow `link` to get a task. Reported by the service. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Resource status. Readiness of the registry. A new `targetSpec` is accepted only when it is `READY`. Reported by the service. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Target specification. Last configuration requested for the registry. Mutable through `PUT .../managedRegistry/&#123;managedRegistryId&#125;`. See RegistryTargetSpec. (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last update of the registry (wire: updatedAt)</td>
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
    <td><a href="#parameter-managed_registry_id"><code>managed_registry_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Get a Managed Private Registry service</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>List Managed Private Registry services</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>The registry runs the latest available Harbor version. Change it later with `targetSpec.version` on `PUT .../managedRegistry/&#123;managedRegistryId&#125;`.&lt;br /&gt;&lt;br /&gt;### Asynchronous creation&lt;br /&gt;&lt;br /&gt;The registry is returned with `resourceStatus` `CREATING` and a `REGISTRY_CREATE` task in `currentTasks`. Poll `GET .../managedRegistry/&#123;managedRegistryId&#125;` until `resourceStatus` is `READY`. `currentState.url` and `currentState.usage` are null until then. Once the registry is `READY`, generate the administrator password with `POST .../managedRegistry/&#123;managedRegistryId&#125;/adminCredentials`.&lt;br /&gt;&lt;br /&gt;### Immutable fields&lt;br /&gt;&lt;br /&gt;`region` cannot change after creation. Create a new registry to change it.</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-managed_registry_id"><code>managed_registry_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>### Asynchronous update&lt;br /&gt;&lt;br /&gt;The new `targetSpec` replaces the previous one, the registry moves to `resourceStatus` `UPDATING` and a `REGISTRY_UPDATE` task starts. Poll `GET .../managedRegistry/&#123;managedRegistryId&#125;` until `resourceStatus` is `READY` and `currentState` reflects the change.&lt;br /&gt;&lt;br /&gt;### Optimistic concurrency&lt;br /&gt;&lt;br /&gt;Send the `checksum` read from the last `GET`. When another update happened in between, the checksums differ and the request is rejected: read the registry again and retry. Omitting `checksum` skips the check.&lt;br /&gt;&lt;br /&gt;### Immutable fields&lt;br /&gt;&lt;br /&gt;`region` is set at creation and is not part of the update body. Create a new registry to change it.&lt;br /&gt;&lt;br /&gt;### Destructive updates&lt;br /&gt;&lt;br /&gt;Changing `authentication.type` deletes every existing Harbor user of the registry once the update task completes. Robot accounts are kept.&lt;br /&gt;&lt;br /&gt;### Rejected requests&lt;br /&gt;&lt;br /&gt;The request is rejected when `resourceStatus` is not `READY`, or when `plan` or `version` is neither the current value nor listed by `GET .../managedRegistry/&#123;managedRegistryId&#125;/capabilities/plan` or `GET .../managedRegistry/&#123;managedRegistryId&#125;/capabilities/version`.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-managed_registry_id"><code>managed_registry_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Deletion is asynchronous: the registry moves to `resourceStatus` `DELETING`, the response echoes it, and a `REGISTRY_DELETE` task then removes it. Poll `GET .../managedRegistry/&#123;managedRegistryId&#125;` until the registry is no longer returned. Every artifact stored in the registry is deleted and cannot be recovered.</td>
</tr>
<tr>
    <td><a href="#admin_credentials"><CopyableCode code="admin_credentials" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-managedRegistryId"><code>managedRegistryId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Generates a new password for the Harbor administrator account and returns it. The previous password stops working immediately. The password is returned only in this response.</td>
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
<tr id="parameter-managedRegistryId">
    <td><CopyableCode code="managedRegistryId" /></td>
    <td><code>string (uuid)</code></td>
    <td>Managed registry ID</td>
</tr>
<tr id="parameter-managed_registry_id">
    <td><CopyableCode code="managed_registry_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Managed registry ID (wire: managedRegistryId)</td>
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

Get a Managed Private Registry service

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
FROM ovh.public_cloud.managed_registries
WHERE managed_registry_id = '{{ managed_registry_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

List Managed Private Registry services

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
FROM ovh.public_cloud.managed_registries
WHERE project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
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

The registry runs the latest available Harbor version. Change it later with `targetSpec.version` on `PUT .../managedRegistry/&#123;managedRegistryId&#125;`.&lt;br /&gt;&lt;br /&gt;### Asynchronous creation&lt;br /&gt;&lt;br /&gt;The registry is returned with `resourceStatus` `CREATING` and a `REGISTRY_CREATE` task in `currentTasks`. Poll `GET .../managedRegistry/&#123;managedRegistryId&#125;` until `resourceStatus` is `READY`. `currentState.url` and `currentState.usage` are null until then. Once the registry is `READY`, generate the administrator password with `POST .../managedRegistry/&#123;managedRegistryId&#125;/adminCredentials`.&lt;br /&gt;&lt;br /&gt;### Immutable fields&lt;br /&gt;&lt;br /&gt;`region` cannot change after creation. Create a new registry to change it.

```sql
INSERT INTO ovh.public_cloud.managed_registries (
target_spec,
project_id
)
SELECT 
'{{ target_spec }}' /* required */,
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
- name: managed_registries
  props:
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the managed_registries resource.
    - name: target_spec
      description: |
        Target specification. Configuration the registry is created with. Mutable through \`PUT .../managedRegistry/{managedRegistryId}\`, except \`region\`, which is immutable. See RegistryTargetSpec.
      value:
        authentication:
          oidc:
            adminGroup: "{{ adminGroup }}"
            autoOnboard: {{ autoOnboard }}
            clientId: "{{ clientId }}"
            clientSecret: "{{ clientSecret }}"
            endpoint: "{{ endpoint }}"
            groupFilter: "{{ groupFilter }}"
            groupsClaim: "{{ groupsClaim }}"
            name: "{{ name }}"
            scope: "{{ scope }}"
            userClaim: "{{ userClaim }}"
            verifyCert: {{ verifyCert }}
          type: "{{ type }}"
        authorizedIps:
          rules:
            - cidr: "{{ cidr }}"
              description: "{{ description }}"
              scopes: "{{ scopes }}"
        name: "{{ name }}"
        plan: "{{ plan }}"
        region: "{{ region }}"
        version: "{{ version }}"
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

### Asynchronous update&lt;br /&gt;&lt;br /&gt;The new `targetSpec` replaces the previous one, the registry moves to `resourceStatus` `UPDATING` and a `REGISTRY_UPDATE` task starts. Poll `GET .../managedRegistry/&#123;managedRegistryId&#125;` until `resourceStatus` is `READY` and `currentState` reflects the change.&lt;br /&gt;&lt;br /&gt;### Optimistic concurrency&lt;br /&gt;&lt;br /&gt;Send the `checksum` read from the last `GET`. When another update happened in between, the checksums differ and the request is rejected: read the registry again and retry. Omitting `checksum` skips the check.&lt;br /&gt;&lt;br /&gt;### Immutable fields&lt;br /&gt;&lt;br /&gt;`region` is set at creation and is not part of the update body. Create a new registry to change it.&lt;br /&gt;&lt;br /&gt;### Destructive updates&lt;br /&gt;&lt;br /&gt;Changing `authentication.type` deletes every existing Harbor user of the registry once the update task completes. Robot accounts are kept.&lt;br /&gt;&lt;br /&gt;### Rejected requests&lt;br /&gt;&lt;br /&gt;The request is rejected when `resourceStatus` is not `READY`, or when `plan` or `version` is neither the current value nor listed by `GET .../managedRegistry/&#123;managedRegistryId&#125;/capabilities/plan` or `GET .../managedRegistry/&#123;managedRegistryId&#125;/capabilities/version`.

```sql
REPLACE ovh.public_cloud.managed_registries
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
managed_registry_id = '{{ managed_registry_id }}' --required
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

Deletion is asynchronous: the registry moves to `resourceStatus` `DELETING`, the response echoes it, and a `REGISTRY_DELETE` task then removes it. Poll `GET .../managedRegistry/&#123;managedRegistryId&#125;` until the registry is no longer returned. Every artifact stored in the registry is deleted and cannot be recovered.

```sql
DELETE FROM ovh.public_cloud.managed_registries
WHERE managed_registry_id = '{{ managed_registry_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="admin_credentials"
    values={[
        { label: 'admin_credentials', value: 'admin_credentials' }
    ]}
>
<TabItem value="admin_credentials">

Generates a new password for the Harbor administrator account and returns it. The previous password stops working immediately. The password is returned only in this response.

```sql
EXEC ovh.public_cloud.managed_registries.admin_credentials 
@managedRegistryId='{{ managedRegistryId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
