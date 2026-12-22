--- 
title: vpn_gateway_connection_tunnels
hide_title: false
hide_table_of_contents: false
keywords:
  - vpn_gateway_connection_tunnels
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the vpn_gateway_connection_tunnels resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>vpn_gateway_connection_tunnels</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="vpn_gateway_connection_tunnels" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.vpn_gateway_connection_tunnels" /></td></tr>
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
    <td>Unique identifier of the IPsec tunnel</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the current target specification. Send it back in the update payload to detect concurrent changes.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date and time the IPsec tunnel was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Observed state of the IPsec tunnel. Null while the IPsec tunnel is being created. (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Asynchronous operations ongoing on the IPsec tunnel (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness of the IPsec tunnel: whether its observed state has converged to its target specification (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last target specification requested for the IPsec tunnel (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date and time the IPsec tunnel was last updated (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

An IPsec tunnel, with its desired specification and its observed state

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
    <td>Unique identifier of the IPsec tunnel</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the current target specification. Send it back in the update payload to detect concurrent changes.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date and time the IPsec tunnel was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Observed state of the IPsec tunnel. Null while the IPsec tunnel is being created. (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Asynchronous operations ongoing on the IPsec tunnel (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness of the IPsec tunnel: whether its observed state has converged to its target specification (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last target specification requested for the IPsec tunnel (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date and time the IPsec tunnel was last updated (wire: updatedAt)</td>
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
    <td><a href="#parameter-connection_id"><code>connection_id</code></a>, <a href="#parameter-gateway_id"><code>gateway_id</code></a>, <a href="#parameter-tunnel_id"><code>tunnel_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Returns the IPsec tunnel and its observed state. `currentState.preSharedKey` holds the key in clear text only for a caller with the optional `vpn/gateway/connection/tunnel/preSharedKey/get` IAM action. It is null otherwise. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-connection_id"><code>connection_id</code></a>, <a href="#parameter-gateway_id"><code>gateway_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Returns the IPsec tunnels of the IPsec connection. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-connection_id"><code>connection_id</code></a>, <a href="#parameter-gateway_id"><code>gateway_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Creates an IPsec tunnel in the IPsec connection. A connection holds at most two tunnels, which fail over to each other. The VPN gateway of the connection must have a public address of the family of the peer. The IKE and IPsec policies must be in the region of the VPN gateway. Refused while the VPN gateway of the connection is being created, updated or deleted: retry once it is READY or ERROR. Creation is asynchronous: follow resourceStatus and currentTasks. READY means the tunnel is configured on the VPN gateway, not that it is up. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-connection_id"><code>connection_id</code></a>, <a href="#parameter-gateway_id"><code>gateway_id</code></a>, <a href="#parameter-tunnel_id"><code>tunnel_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>The target specification replaces the previous one as a whole: peer, priority, enabled, dpd, mtu and initiator must be sent, and bgp too when the connection routingMode is BGP. A description left null is removed, and a localId left null goes back to the public address of the VPN gateway. Send the checksum of the last GET to reject the update with a checksum mismatch when someone changed the resource in between. The pre-shared key is the exception: null keeps the current one. The tunnel is configured again with the new settings. Refused while the VPN gateway of the connection is being created, updated or deleted: retry once it is READY or ERROR. The update is asynchronous: follow resourceStatus and currentTasks. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-connection_id"><code>connection_id</code></a>, <a href="#parameter-gateway_id"><code>gateway_id</code></a>, <a href="#parameter-tunnel_id"><code>tunnel_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-force"><code>force</code></a></td>
    <td>Deletes the IPsec tunnel and tears it down. The deletion is refused while the VPN gateway of the IPsec connection is being created, updated or deleted. Retry once the VPN gateway is `READY` or `ERROR`. Deletion is asynchronous. The IPsec tunnel stays listed with `resourceStatus` `DELETING` until it is gone. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#action"><CopyableCode code="action" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-connectionId"><code>connectionId</code></a>, <a href="#parameter-gatewayId"><code>gatewayId</code></a>, <a href="#parameter-tunnelId"><code>tunnelId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-type"><code>type</code></a></td>
    <td></td>
    <td>Runs an action on the IPsec tunnel. The only action is `REGENERATE_PRE_SHARED_KEY`. It gives the tunnel a new random pre-shared key. Read it in `currentState.preSharedKey` of the tunnel GET, and configure it on the remote device. The tunnel stays down until both ends use the new key. Refused while the VPN gateway of the connection or the tunnel is being created, updated or deleted. The action is asynchronous: follow `resourceStatus` and `currentTasks`. (Alpha version)</td>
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
<tr id="parameter-connectionId">
    <td><CopyableCode code="connectionId" /></td>
    <td><code>string (uuid)</code></td>
    <td>Connection ID</td>
</tr>
<tr id="parameter-connection_id">
    <td><CopyableCode code="connection_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Connection ID (wire: connectionId)</td>
</tr>
<tr id="parameter-gatewayId">
    <td><CopyableCode code="gatewayId" /></td>
    <td><code>string (uuid)</code></td>
    <td>Gateway ID</td>
</tr>
<tr id="parameter-gateway_id">
    <td><CopyableCode code="gateway_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Gateway ID (wire: gatewayId)</td>
</tr>
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
</tr>
<tr id="parameter-tunnelId">
    <td><CopyableCode code="tunnelId" /></td>
    <td><code>string (uuid)</code></td>
    <td>Tunnel ID</td>
</tr>
<tr id="parameter-tunnel_id">
    <td><CopyableCode code="tunnel_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Tunnel ID (wire: tunnelId)</td>
</tr>
<tr id="parameter-force">
    <td><CopyableCode code="force" /></td>
    <td><code>boolean</code></td>
    <td>Whether to force the deletion. It has no effect on this resource. The deletion never waits for the resources that use the IPsec tunnel.</td>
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

Returns the IPsec tunnel and its observed state. `currentState.preSharedKey` holds the key in clear text only for a caller with the optional `vpn/gateway/connection/tunnel/preSharedKey/get` IAM action. It is null otherwise. (Alpha version)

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
FROM ovh.public_cloud.vpn_gateway_connection_tunnels
WHERE connection_id = '{{ connection_id }}' -- required
AND gateway_id = '{{ gateway_id }}' -- required
AND tunnel_id = '{{ tunnel_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Returns the IPsec tunnels of the IPsec connection. (Alpha version)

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
FROM ovh.public_cloud.vpn_gateway_connection_tunnels
WHERE connection_id = '{{ connection_id }}' -- required
AND gateway_id = '{{ gateway_id }}' -- required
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

Creates an IPsec tunnel in the IPsec connection. A connection holds at most two tunnels, which fail over to each other. The VPN gateway of the connection must have a public address of the family of the peer. The IKE and IPsec policies must be in the region of the VPN gateway. Refused while the VPN gateway of the connection is being created, updated or deleted: retry once it is READY or ERROR. Creation is asynchronous: follow resourceStatus and currentTasks. READY means the tunnel is configured on the VPN gateway, not that it is up. (Alpha version)

```sql
INSERT INTO ovh.public_cloud.vpn_gateway_connection_tunnels (
target_spec,
connection_id,
gateway_id,
project_id
)
SELECT 
'{{ target_spec }}' /* required */,
'{{ connection_id }}',
'{{ gateway_id }}',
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
- name: vpn_gateway_connection_tunnels
  props:
    - name: connection_id
      value: "{{ connection_id }}"
      description: Required parameter for the vpn_gateway_connection_tunnels resource.
    - name: gateway_id
      value: "{{ gateway_id }}"
      description: Required parameter for the vpn_gateway_connection_tunnels resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the vpn_gateway_connection_tunnels resource.
    - name: target_spec
      description: |
        Desired specification of the IPsec tunnel to create
      value:
        bgp:
          peerIp: "{{ peerIp }}"
          tunnelIp: "{{ tunnelIp }}"
        description: "{{ description }}"
        dpd:
          action: "{{ action }}"
          interval: {{ interval }}
        enabled: {{ enabled }}
        ike:
          id: "{{ id }}"
        initiator: "{{ initiator }}"
        ipsec:
          id: "{{ id }}"
        localId: "{{ localId }}"
        mtu: {{ mtu }}
        name: "{{ name }}"
        peer:
          id: "{{ id }}"
          ip: "{{ ip }}"
        preSharedKey: "{{ preSharedKey }}"
        priority: {{ priority }}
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

The target specification replaces the previous one as a whole: peer, priority, enabled, dpd, mtu and initiator must be sent, and bgp too when the connection routingMode is BGP. A description left null is removed, and a localId left null goes back to the public address of the VPN gateway. Send the checksum of the last GET to reject the update with a checksum mismatch when someone changed the resource in between. The pre-shared key is the exception: null keeps the current one. The tunnel is configured again with the new settings. Refused while the VPN gateway of the connection is being created, updated or deleted: retry once it is READY or ERROR. The update is asynchronous: follow resourceStatus and currentTasks. (Alpha version)

```sql
REPLACE ovh.public_cloud.vpn_gateway_connection_tunnels
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
connection_id = '{{ connection_id }}' --required
AND gateway_id = '{{ gateway_id }}' --required
AND tunnel_id = '{{ tunnel_id }}' --required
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

Deletes the IPsec tunnel and tears it down. The deletion is refused while the VPN gateway of the IPsec connection is being created, updated or deleted. Retry once the VPN gateway is `READY` or `ERROR`. Deletion is asynchronous. The IPsec tunnel stays listed with `resourceStatus` `DELETING` until it is gone. (Alpha version)

```sql
DELETE FROM ovh.public_cloud.vpn_gateway_connection_tunnels
WHERE connection_id = '{{ connection_id }}' --required
AND gateway_id = '{{ gateway_id }}' --required
AND tunnel_id = '{{ tunnel_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
AND force = '{{ force }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="action"
    values={[
        { label: 'action', value: 'action' }
    ]}
>
<TabItem value="action">

Runs an action on the IPsec tunnel. The only action is `REGENERATE_PRE_SHARED_KEY`. It gives the tunnel a new random pre-shared key. Read it in `currentState.preSharedKey` of the tunnel GET, and configure it on the remote device. The tunnel stays down until both ends use the new key. Refused while the VPN gateway of the connection or the tunnel is being created, updated or deleted. The action is asynchronous: follow `resourceStatus` and `currentTasks`. (Alpha version)

```sql
EXEC ovh.public_cloud.vpn_gateway_connection_tunnels.action 
@connectionId='{{ connectionId }}' --required, 
@gatewayId='{{ gatewayId }}' --required, 
@tunnelId='{{ tunnelId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set 
@@json=
'{
"checksum": "{{ checksum }}", 
"type": "{{ type }}"
}'
;
```
</TabItem>
</Tabs>
