--- 
title: region_loadbalancing_pools
hide_title: false
hide_table_of_contents: false
keywords:
  - region_loadbalancing_pools
  - cloud_network
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the region_loadbalancing_pools resource in the ovh cloud_network service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>region_loadbalancing_pools</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="region_loadbalancing_pools" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.cloud_network.region_loadbalancing_pools" /></td></tr>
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
    <td>ID of the resource</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the resource</td>
</tr>
<tr>
    <td><CopyableCode code="listener_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>ID of the listener (wire: listenerId)</td>
</tr>
<tr>
    <td><CopyableCode code="loadbalancer_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>ID of the loadbalancer (wire: loadbalancerId)</td>
</tr>
<tr>
    <td><CopyableCode code="algorithm" /></td>
    <td><code>string</code></td>
    <td>Algorithm of the pool (leastConnections, roundRobin, sourceIP)</td>
</tr>
<tr>
    <td><CopyableCode code="operating_status" /></td>
    <td><code>string</code></td>
    <td>Operating status of the resource (degraded, draining, error, noMonitor, offline, online) (wire: operatingStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="protocol" /></td>
    <td><code>string</code></td>
    <td>Protocol of the pool (http, https, proxy, proxyV2, sctp, tcp, udp)</td>
</tr>
<tr>
    <td><CopyableCode code="provisioning_status" /></td>
    <td><code>string</code></td>
    <td>Provisioning status of the resource (active, creating, deleted, deleting, error, updating) (wire: provisioningStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="session_persistence" /></td>
    <td><code>object</code></td>
    <td>Information about session persistence (wire: sessionPersistence)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Pool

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
    <td>ID of the resource</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the resource</td>
</tr>
<tr>
    <td><CopyableCode code="listener_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>ID of the listener (wire: listenerId)</td>
</tr>
<tr>
    <td><CopyableCode code="loadbalancer_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>ID of the loadbalancer (wire: loadbalancerId)</td>
</tr>
<tr>
    <td><CopyableCode code="algorithm" /></td>
    <td><code>string</code></td>
    <td>Algorithm of the pool (leastConnections, roundRobin, sourceIP)</td>
</tr>
<tr>
    <td><CopyableCode code="operating_status" /></td>
    <td><code>string</code></td>
    <td>Operating status of the resource (degraded, draining, error, noMonitor, offline, online) (wire: operatingStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="protocol" /></td>
    <td><code>string</code></td>
    <td>Protocol of the pool (http, https, proxy, proxyV2, sctp, tcp, udp)</td>
</tr>
<tr>
    <td><CopyableCode code="provisioning_status" /></td>
    <td><code>string</code></td>
    <td>Provisioning status of the resource (active, creating, deleted, deleting, error, updating) (wire: provisioningStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="session_persistence" /></td>
    <td><code>object</code></td>
    <td>Information about session persistence (wire: sessionPersistence)</td>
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
    <td><a href="#parameter-pool_id"><code>pool_id</code></a>, <a href="#parameter-region_name"><code>region_name</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get details about a loadbalancer pool</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region_name"><code>region_name</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-loadbalancer_id"><code>loadbalancer_id</code></a></td>
    <td>List your loadbalancer pools</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-region_name"><code>region_name</code></a>, <a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-algorithm"><code>algorithm</code></a>, <a href="#parameter-protocol"><code>protocol</code></a></td>
    <td></td>
    <td>Create a loadbalancer pool</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-pool_id"><code>pool_id</code></a>, <a href="#parameter-region_name"><code>region_name</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Update a loadbalancer pool</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-pool_id"><code>pool_id</code></a>, <a href="#parameter-region_name"><code>region_name</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Delete a loadbalancer pool</td>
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
<tr id="parameter-pool_id">
    <td><CopyableCode code="pool_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Pool ID (wire: poolId)</td>
</tr>
<tr id="parameter-region_name">
    <td><CopyableCode code="region_name" /></td>
    <td><code>string</code></td>
    <td>Region name (wire: regionName)</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
</tr>
<tr id="parameter-loadbalancer_id">
    <td><CopyableCode code="loadbalancer_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Filter by loadbalancer (wire: loadbalancerId)</td>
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

Get details about a loadbalancer pool

```sql
SELECT
id,
name,
listener_id,
loadbalancer_id,
algorithm,
operating_status,
protocol,
provisioning_status,
session_persistence
FROM ovh.cloud_network.region_loadbalancing_pools
WHERE pool_id = '{{ pool_id }}' -- required
AND region_name = '{{ region_name }}' -- required
AND service_name = '{{ service_name }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

List your loadbalancer pools

```sql
SELECT
id,
name,
listener_id,
loadbalancer_id,
algorithm,
operating_status,
protocol,
provisioning_status,
session_persistence
FROM ovh.cloud_network.region_loadbalancing_pools
WHERE region_name = '{{ region_name }}' -- required
AND service_name = '{{ service_name }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
AND loadbalancer_id = '{{ loadbalancer_id }}'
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

Create a loadbalancer pool

```sql
INSERT INTO ovh.cloud_network.region_loadbalancing_pools (
algorithm,
listener_id,
loadbalancer_id,
name,
protocol,
session_persistence,
region_name,
service_name
)
SELECT 
'{{ algorithm }}' /* required */,
'{{ listener_id }}',
'{{ loadbalancer_id }}',
'{{ name }}',
'{{ protocol }}' /* required */,
'{{ session_persistence }}',
'{{ region_name }}',
'{{ service_name }}'
RETURNING
id,
name,
listener_id,
loadbalancer_id,
algorithm,
operating_status,
protocol,
provisioning_status,
session_persistence
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: region_loadbalancing_pools
  props:
    - name: region_name
      value: "{{ region_name }}"
      description: Required parameter for the region_loadbalancing_pools resource.
    - name: service_name
      value: "{{ service_name }}"
      description: Required parameter for the region_loadbalancing_pools resource.
    - name: algorithm
      value: "{{ algorithm }}"
      description: |
        Algorithm of the pool
      valid_values: ['leastConnections', 'roundRobin', 'sourceIP']
    - name: listener_id
      value: "{{ listener_id }}"
      description: |
        ID of the listener
    - name: loadbalancer_id
      value: "{{ loadbalancer_id }}"
      description: |
        ID of the loadbalancer
    - name: name
      value: "{{ name }}"
      description: |
        Name of the resource
    - name: protocol
      value: "{{ protocol }}"
      description: |
        Protocol of the pool
      valid_values: ['http', 'https', 'proxy', 'proxyV2', 'sctp', 'tcp', 'udp']
    - name: session_persistence
      description: |
        Information about session persistence
      value:
        cookieName: "{{ cookieName }}"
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

Update a loadbalancer pool

```sql
REPLACE ovh.cloud_network.region_loadbalancing_pools
SET 
algorithm = '{{ algorithm }}',
name = '{{ name }}',
session_persistence = '{{ session_persistence }}'
WHERE 
pool_id = '{{ pool_id }}' --required
AND region_name = '{{ region_name }}' --required
AND service_name = '{{ service_name }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
RETURNING
id,
name,
listener_id,
loadbalancer_id,
algorithm,
operating_status,
protocol,
provisioning_status,
session_persistence;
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

Delete a loadbalancer pool

```sql
DELETE FROM ovh.cloud_network.region_loadbalancing_pools
WHERE pool_id = '{{ pool_id }}' --required
AND region_name = '{{ region_name }}' --required
AND service_name = '{{ service_name }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
