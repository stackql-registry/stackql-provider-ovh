--- 
title: http_farm_servers
hide_title: false
hide_table_of_contents: false
keywords:
  - http_farm_servers
  - ip_loadbalancing
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the http_farm_servers resource in the ovh ip_loadbalancing service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>http_farm_servers</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="http_farm_servers" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.ip_loadbalancing.http_farm_servers" /></td></tr>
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
    <td><CopyableCode code="backend_id" /></td>
    <td><code>integer</code></td>
    <td>farm id (wire: backendId)</td>
</tr>
<tr>
    <td><CopyableCode code="server_id" /></td>
    <td><code>integer</code></td>
    <td>Id of your server (wire: serverId)</td>
</tr>
<tr>
    <td><CopyableCode code="display_name" /></td>
    <td><code>string</code></td>
    <td>Human readable name for your server, this field is for you (wire: displayName)</td>
</tr>
<tr>
    <td><CopyableCode code="address" /></td>
    <td><code>string (ipv4)</code></td>
    <td>Address of your server (example: 192.0.2.0)</td>
</tr>
<tr>
    <td><CopyableCode code="backup" /></td>
    <td><code>boolean</code></td>
    <td>Backup state. Default: 'false'</td>
</tr>
<tr>
    <td><CopyableCode code="chain" /></td>
    <td><code>string</code></td>
    <td>Certificate chain. Allow server certificate verification (Avoid man-in-the-middle attacks)</td>
</tr>
<tr>
    <td><CopyableCode code="cookie" /></td>
    <td><code>string</code></td>
    <td>Server cookie value configured for cookie stickiness</td>
</tr>
<tr>
    <td><CopyableCode code="on_marked_down" /></td>
    <td><code>string</code></td>
    <td>Set action when backend marked down. (No action if null) (shutdown-sessions) (wire: onMarkedDown)</td>
</tr>
<tr>
    <td><CopyableCode code="port" /></td>
    <td><code>integer</code></td>
    <td>Port attached to your server. Inherited from farm if null</td>
</tr>
<tr>
    <td><CopyableCode code="probe" /></td>
    <td><code>boolean</code></td>
    <td>Probe state. Default: 'false'</td>
</tr>
<tr>
    <td><CopyableCode code="proxy_protocol_version" /></td>
    <td><code>string</code></td>
    <td>Disabled if null. Send PROXY protocol header. Requires a compatible server. (v1, v2, v2-ssl, v2-ssl-cn) (wire: proxyProtocolVersion)</td>
</tr>
<tr>
    <td><CopyableCode code="server_state" /></td>
    <td><code>array</code></td>
    <td>Server state (wire: serverState)</td>
</tr>
<tr>
    <td><CopyableCode code="ssl" /></td>
    <td><code>boolean</code></td>
    <td>SSL ciphering. Probes will also be sent ciphered. Default: 'false'</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Status attached to your server (active, inactive)</td>
</tr>
<tr>
    <td><CopyableCode code="weight" /></td>
    <td><code>integer</code></td>
    <td>Weight value. Defaults to 1. 0 if not used in load balancing. Servers with higher weight get more requests.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

HTTP Farm's Server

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
    <td><CopyableCode code="backend_id" /></td>
    <td><code>integer</code></td>
    <td>farm id (wire: backendId)</td>
</tr>
<tr>
    <td><CopyableCode code="server_id" /></td>
    <td><code>integer</code></td>
    <td>Id of your server (wire: serverId)</td>
</tr>
<tr>
    <td><CopyableCode code="display_name" /></td>
    <td><code>string</code></td>
    <td>Human readable name for your server, this field is for you (wire: displayName)</td>
</tr>
<tr>
    <td><CopyableCode code="address" /></td>
    <td><code>string (ipv4)</code></td>
    <td>Address of your server (example: 192.0.2.0)</td>
</tr>
<tr>
    <td><CopyableCode code="backup" /></td>
    <td><code>boolean</code></td>
    <td>Backup state. Default: 'false'</td>
</tr>
<tr>
    <td><CopyableCode code="chain" /></td>
    <td><code>string</code></td>
    <td>Certificate chain. Allow server certificate verification (Avoid man-in-the-middle attacks)</td>
</tr>
<tr>
    <td><CopyableCode code="cookie" /></td>
    <td><code>string</code></td>
    <td>Server cookie value configured for cookie stickiness</td>
</tr>
<tr>
    <td><CopyableCode code="on_marked_down" /></td>
    <td><code>string</code></td>
    <td>Set action when backend marked down. (No action if null) (shutdown-sessions) (wire: onMarkedDown)</td>
</tr>
<tr>
    <td><CopyableCode code="port" /></td>
    <td><code>integer</code></td>
    <td>Port attached to your server. Inherited from farm if null</td>
</tr>
<tr>
    <td><CopyableCode code="probe" /></td>
    <td><code>boolean</code></td>
    <td>Probe state. Default: 'false'</td>
</tr>
<tr>
    <td><CopyableCode code="proxy_protocol_version" /></td>
    <td><code>string</code></td>
    <td>Disabled if null. Send PROXY protocol header. Requires a compatible server. (v1, v2, v2-ssl, v2-ssl-cn) (wire: proxyProtocolVersion)</td>
</tr>
<tr>
    <td><CopyableCode code="server_state" /></td>
    <td><code>array</code></td>
    <td>Server state (wire: serverState)</td>
</tr>
<tr>
    <td><CopyableCode code="ssl" /></td>
    <td><code>boolean</code></td>
    <td>SSL ciphering. Probes will also be sent ciphered. Default: 'false'</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Status attached to your server (active, inactive)</td>
</tr>
<tr>
    <td><CopyableCode code="weight" /></td>
    <td><code>integer</code></td>
    <td>Weight value. Defaults to 1. 0 if not used in load balancing. Servers with higher weight get more requests.</td>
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
    <td><a href="#parameter-farm_id"><code>farm_id</code></a>, <a href="#parameter-server_id"><code>server_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get a farm server</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-farm_id"><code>farm_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-address"><code>address</code></a>, <a href="#parameter-cookie"><code>cookie</code></a>, <a href="#parameter-status"><code>status</code></a>, <a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List farm servers</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-farm_id"><code>farm_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-address"><code>address</code></a>, <a href="#parameter-status"><code>status</code></a></td>
    <td></td>
    <td>Create a farm server</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-farm_id"><code>farm_id</code></a>, <a href="#parameter-server_id"><code>server_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Update a farm server</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-farm_id"><code>farm_id</code></a>, <a href="#parameter-server_id"><code>server_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Delete a farm server</td>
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
<tr id="parameter-farm_id">
    <td><CopyableCode code="farm_id" /></td>
    <td><code>integer</code></td>
    <td>Id of your farm (wire: farmId)</td>
</tr>
<tr id="parameter-server_id">
    <td><CopyableCode code="server_id" /></td>
    <td><code>integer</code></td>
    <td>Id of your server (wire: serverId)</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>The internal name of your IP load balancing (wire: serviceName)</td>
</tr>
<tr id="parameter-address">
    <td><CopyableCode code="address" /></td>
    <td><code>string (ipv4)</code></td>
    <td>Filter the value of address property (=)</td>
</tr>
<tr id="parameter-cookie">
    <td><CopyableCode code="cookie" /></td>
    <td><code>string</code></td>
    <td>Filter the value of cookie property (like)</td>
</tr>
<tr id="parameter-status">
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Filter the value of status property (=)</td>
</tr>
<tr id="parameter-x_pagination_mode">
    <td><CopyableCode code="x_pagination_mode" /></td>
    <td><code>string</code></td>
    <td>Sent as CachedObjectList-Pages by default so the list returns the full objects rather than their identifiers. (wire: X-Pagination-Mode)</td>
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

Get a farm server

```sql
SELECT
backend_id,
server_id,
display_name,
address,
backup,
chain,
cookie,
on_marked_down,
port,
probe,
proxy_protocol_version,
server_state,
ssl,
status,
weight
FROM ovh.ip_loadbalancing.http_farm_servers
WHERE farm_id = '{{ farm_id }}' -- required
AND server_id = '{{ server_id }}' -- required
AND service_name = '{{ service_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

List farm servers

```sql
SELECT
backend_id,
server_id,
display_name,
address,
backup,
chain,
cookie,
on_marked_down,
port,
probe,
proxy_protocol_version,
server_state,
ssl,
status,
weight
FROM ovh.ip_loadbalancing.http_farm_servers
WHERE farm_id = '{{ farm_id }}' -- required
AND service_name = '{{ service_name }}' -- required
AND address = '{{ address }}'
AND cookie = '{{ cookie }}'
AND status = '{{ status }}'
AND x_pagination_mode = '{{ x_pagination_mode }}'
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

Create a farm server

```sql
INSERT INTO ovh.ip_loadbalancing.http_farm_servers (
address,
backup,
chain,
cookie,
display_name,
on_marked_down,
port,
probe,
proxy_protocol_version,
ssl,
status,
weight,
farm_id,
service_name
)
SELECT 
'{{ address }}' /* required */,
{{ backup }},
'{{ chain }}',
'{{ cookie }}',
'{{ display_name }}',
'{{ on_marked_down }}',
{{ port }},
{{ probe }},
'{{ proxy_protocol_version }}',
{{ ssl }},
'{{ status }}' /* required */,
{{ weight }},
'{{ farm_id }}',
'{{ service_name }}'
RETURNING
backend_id,
server_id,
display_name,
address,
backup,
chain,
cookie,
on_marked_down,
port,
probe,
proxy_protocol_version,
server_state,
ssl,
status,
weight
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: http_farm_servers
  props:
    - name: farm_id
      value: {{ farm_id }}
      description: Required parameter for the http_farm_servers resource.
    - name: service_name
      value: "{{ service_name }}"
      description: Required parameter for the http_farm_servers resource.
    - name: address
      value: "{{ address }}"
      description: |
        IPv4 address (e.g., 192.0.2.0)
    - name: backup
      value: {{ backup }}
      description: |
        Set server as backup. Default: 'false'
    - name: chain
      value: "{{ chain }}"
      description: |
        Certificate chain. Allow server certificate verification (Avoid man-in-the-middle attacks)
    - name: cookie
      value: "{{ cookie }}"
      description: |
        Set the cookie value used when 'cookie' stickiness is set in the farm. Auto generate the cookie if none provided and required.
    - name: display_name
      value: "{{ display_name }}"
      description: |
        Human readable name for your server, this field is for you
    - name: on_marked_down
      value: "{{ on_marked_down }}"
      description: |
        Enable action when backend marked down. (No action if null)
      valid_values: ['shutdown-sessions']
    - name: port
      value: {{ port }}
      description: |
        Port attached to your server ([1..49151]). Inherited from farm if null
    - name: probe
      value: {{ probe }}
      description: |
        Enable/disable probe. Default: 'false'
    - name: proxy_protocol_version
      value: "{{ proxy_protocol_version }}"
      description: |
        Disabled if null. Send PROXY protocol header. Requires a compatible server.
      valid_values: ['v1', 'v2', 'v2-ssl', 'v2-ssl-cn']
    - name: ssl
      value: {{ ssl }}
      description: |
        SSL ciphering. Probes will also be sent ciphered. Default: 'false'
    - name: status
      value: "{{ status }}"
      description: |
        Possible values for server status
      valid_values: ['active', 'inactive']
    - name: weight
      value: {{ weight }}
      description: |
        Set weight on that server [1..256]. 0 if not used in load balancing. 1 if left null. Servers with higher weight get more requests.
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

Update a farm server

```sql
REPLACE ovh.ip_loadbalancing.http_farm_servers
SET 
backup = {{ backup }},
chain = '{{ chain }}',
cookie = '{{ cookie }}',
display_name = '{{ display_name }}',
on_marked_down = '{{ on_marked_down }}',
port = {{ port }},
probe = {{ probe }},
proxy_protocol_version = '{{ proxy_protocol_version }}',
ssl = {{ ssl }},
status = '{{ status }}',
weight = {{ weight }}
WHERE 
farm_id = '{{ farm_id }}' --required
AND server_id = '{{ server_id }}' --required
AND service_name = '{{ service_name }}' --required;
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

Delete a farm server

```sql
DELETE FROM ovh.ip_loadbalancing.http_farm_servers
WHERE farm_id = '{{ farm_id }}' --required
AND server_id = '{{ server_id }}' --required
AND service_name = '{{ service_name }}' --required
;
```
</TabItem>
</Tabs>
