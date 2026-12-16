--- 
title: managed_kubernetes
hide_title: false
hide_table_of_contents: false
keywords:
  - managed_kubernetes
  - public_cloud_kubernetes
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the managed_kubernetes resource in the ovh public_cloud_kubernetes service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>managed_kubernetes</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="managed_kubernetes" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_kubernetes.managed_kubernetes" /></td></tr>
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
    <td>Unique identifier of the cluster</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Concurrency control hash of the target specification</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Cluster creation timestamp (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Actual cluster state (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>In-progress asynchronous operations on the cluster (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Current lifecycle status of the cluster (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Desired cluster specification (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last cluster modification timestamp (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A managed Kubernetes cluster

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
    <td>Unique identifier of the cluster</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Concurrency control hash of the target specification</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Cluster creation timestamp (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Actual cluster state (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>In-progress asynchronous operations on the cluster (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Current lifecycle status of the cluster (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Desired cluster specification (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last cluster modification timestamp (wire: updatedAt)</td>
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
    <td><a href="#parameter-managed_kubernetes_id"><code>managed_kubernetes_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Get a managed Kubernetes cluster (Beta version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>List managed Kubernetes clusters (Beta version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Create a managed Kubernetes cluster (Beta version)</td>
</tr>
<tr>
    <td><a href="#update"><CopyableCode code="update" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-managed_kubernetes_id"><code>managed_kubernetes_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Update a managed Kubernetes cluster (Beta version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-managed_kubernetes_id"><code>managed_kubernetes_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Delete a managed Kubernetes cluster (Beta version)</td>
</tr>
<tr>
    <td><a href="#restart"><CopyableCode code="restart" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-managedKubernetesId"><code>managedKubernetesId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Restart the control plane of a managed Kubernetes cluster (Beta version)</td>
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
<tr id="parameter-managedKubernetesId">
    <td><CopyableCode code="managedKubernetesId" /></td>
    <td><code>string (uuid)</code></td>
    <td>Managed kubernetes ID</td>
</tr>
<tr id="parameter-managed_kubernetes_id">
    <td><CopyableCode code="managed_kubernetes_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Managed kubernetes ID (wire: managedKubernetesId)</td>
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

Get a managed Kubernetes cluster (Beta version)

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
FROM ovh.public_cloud_kubernetes.managed_kubernetes
WHERE managed_kubernetes_id = '{{ managed_kubernetes_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

List managed Kubernetes clusters (Beta version)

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
FROM ovh.public_cloud_kubernetes.managed_kubernetes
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

Create a managed Kubernetes cluster (Beta version)

```sql
INSERT INTO ovh.public_cloud_kubernetes.managed_kubernetes (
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
- name: managed_kubernetes
  props:
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the managed_kubernetes resource.
    - name: target_spec
      description: |
        Desired cluster specification
      value:
        apiServer:
          access:
            authorizedIps:
              rules:
                - cidr: "{{ cidr }}"
          admissionPlugins: "{{ admissionPlugins }}"
        authentication:
          oidc:
            caContent: "{{ caContent }}"
            clientId: "{{ clientId }}"
            groupsClaim:
              - "{{ groupsClaim }}"
            groupsPrefix: "{{ groupsPrefix }}"
            issuerUrl: "{{ issuerUrl }}"
            requiredClaim:
              - "{{ requiredClaim }}"
            signingAlgs:
              - "{{ signingAlgs }}"
            usernameClaim: "{{ usernameClaim }}"
            usernamePrefix: "{{ usernamePrefix }}"
          type: "{{ type }}"
        autoUpgrade:
          patch:
            enabled: {{ enabled }}
        cni:
          canal:
            kubeProxy:
              iptables:
                minSyncPeriod: "{{ minSyncPeriod }}"
                syncPeriod: "{{ syncPeriod }}"
              ipvs:
                minSyncPeriod: "{{ minSyncPeriod }}"
                scheduler: "{{ scheduler }}"
                syncPeriod: "{{ syncPeriod }}"
                tcpFinTimeout: "{{ tcpFinTimeout }}"
                tcpTimeout: "{{ tcpTimeout }}"
                udpTimeout: "{{ udpTimeout }}"
              mode: "{{ mode }}"
          cilium:
            clusterId: {{ clusterId }}
            clusterMesh:
              apiServer:
                nodePort: {{ nodePort }}
                serviceType: "{{ serviceType }}"
              enabled: {{ enabled }}
            hubble:
              enabled: {{ enabled }}
              relay:
                enabled: {{ enabled }}
              ui:
                backendResources: "{{ backendResources }}"
                enabled: {{ enabled }}
                frontendResources: "{{ frontendResources }}"
          type: "{{ type }}"
        ipAllocationPolicy:
          pods: "{{ pods }}"
          services: "{{ services }}"
        name: "{{ name }}"
        network:
          type: "{{ type }}"
          vrack:
            defaultEgress:
              type: "{{ type }}"
              userGateway:
                ip: "{{ ip }}"
            loadBalancerSubnetId: "{{ loadBalancerSubnetId }}"
            privateNetworkId: "{{ privateNetworkId }}"
            subnetId: "{{ subnetId }}"
        plan: "{{ plan }}"
        region: "{{ region }}"
        version: "{{ version }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update"
    values={[
        { label: 'update', value: 'update' }
    ]}
>
<TabItem value="update">

Update a managed Kubernetes cluster (Beta version)

```sql
UPDATE ovh.public_cloud_kubernetes.managed_kubernetes
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
managed_kubernetes_id = '{{ managed_kubernetes_id }}' --required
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

Delete a managed Kubernetes cluster (Beta version)

```sql
DELETE FROM ovh.public_cloud_kubernetes.managed_kubernetes
WHERE managed_kubernetes_id = '{{ managed_kubernetes_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="restart"
    values={[
        { label: 'restart', value: 'restart' }
    ]}
>
<TabItem value="restart">

Restart the control plane of a managed Kubernetes cluster (Beta version)

```sql
EXEC ovh.public_cloud_kubernetes.managed_kubernetes.restart 
@managedKubernetesId='{{ managedKubernetesId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set 
@@json=
'{
"force": {{ force }}
}'
;
```
</TabItem>
</Tabs>
