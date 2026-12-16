--- 
title: operations
hide_title: false
hide_table_of_contents: false
keywords:
  - operations
  - dbaas_logs
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the operations resource in the ovh dbaas_logs service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>operations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="operations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.dbaas_logs.operations" /></td></tr>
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
    <td><CopyableCode code="alias_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Alias used (wire: aliasId)</td>
</tr>
<tr>
    <td><CopyableCode code="dashboard_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Dashboard used (wire: dashboardId)</td>
</tr>
<tr>
    <td><CopyableCode code="encryption_key_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Encryption key used (wire: encryptionKeyId)</td>
</tr>
<tr>
    <td><CopyableCode code="index_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Index used (wire: indexId)</td>
</tr>
<tr>
    <td><CopyableCode code="input_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Input used (wire: inputId)</td>
</tr>
<tr>
    <td><CopyableCode code="operation_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Operation ID (wire: operationId)</td>
</tr>
<tr>
    <td><CopyableCode code="osd_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>OpenSearch Dashboards used (wire: osdId)</td>
</tr>
<tr>
    <td><CopyableCode code="role_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Role used (wire: roleId)</td>
</tr>
<tr>
    <td><CopyableCode code="stream_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Stream used (wire: streamId)</td>
</tr>
<tr>
    <td><CopyableCode code="subscription_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Subscription used (wire: subscriptionId)</td>
</tr>
<tr>
    <td><CopyableCode code="tenant_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Metrics tenant used (wire: tenantId)</td>
</tr>
<tr>
    <td><CopyableCode code="token_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Token used (wire: tokenId)</td>
</tr>
<tr>
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>Service name (wire: serviceName)</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Operation creation (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="state" /></td>
    <td><code>string</code></td>
    <td>Operation status (FAILURE, PENDING, RECEIVED, RETRY, REVOKED, RUNNING, STARTED, SUCCESS)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Operation last update (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Asynchronous operation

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
    <td><CopyableCode code="alias_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Alias used (wire: aliasId)</td>
</tr>
<tr>
    <td><CopyableCode code="dashboard_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Dashboard used (wire: dashboardId)</td>
</tr>
<tr>
    <td><CopyableCode code="encryption_key_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Encryption key used (wire: encryptionKeyId)</td>
</tr>
<tr>
    <td><CopyableCode code="index_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Index used (wire: indexId)</td>
</tr>
<tr>
    <td><CopyableCode code="input_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Input used (wire: inputId)</td>
</tr>
<tr>
    <td><CopyableCode code="operation_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Operation ID (wire: operationId)</td>
</tr>
<tr>
    <td><CopyableCode code="osd_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>OpenSearch Dashboards used (wire: osdId)</td>
</tr>
<tr>
    <td><CopyableCode code="role_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Role used (wire: roleId)</td>
</tr>
<tr>
    <td><CopyableCode code="stream_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Stream used (wire: streamId)</td>
</tr>
<tr>
    <td><CopyableCode code="subscription_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Subscription used (wire: subscriptionId)</td>
</tr>
<tr>
    <td><CopyableCode code="tenant_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Metrics tenant used (wire: tenantId)</td>
</tr>
<tr>
    <td><CopyableCode code="token_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Token used (wire: tokenId)</td>
</tr>
<tr>
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>Service name (wire: serviceName)</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Operation creation (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="state" /></td>
    <td><code>string</code></td>
    <td>Operation status (FAILURE, PENDING, RECEIVED, RETRY, REVOKED, RUNNING, STARTED, SUCCESS)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Operation last update (wire: updatedAt)</td>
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
    <td><a href="#parameter-operation_id"><code>operation_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Returns the operation.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>Returns the operations of the Logs Data Platform service.</td>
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
<tr id="parameter-operation_id">
    <td><CopyableCode code="operation_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Operation ID (wire: operationId)</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>Service name (wire: serviceName)</td>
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

Returns the operation.

```sql
SELECT
alias_id,
dashboard_id,
encryption_key_id,
index_id,
input_id,
operation_id,
osd_id,
role_id,
stream_id,
subscription_id,
tenant_id,
token_id,
service_name,
created_at,
state,
updated_at
FROM ovh.dbaas_logs.operations
WHERE operation_id = '{{ operation_id }}' -- required
AND service_name = '{{ service_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

Returns the operations of the Logs Data Platform service.

```sql
SELECT
alias_id,
dashboard_id,
encryption_key_id,
index_id,
input_id,
operation_id,
osd_id,
role_id,
stream_id,
subscription_id,
tenant_id,
token_id,
service_name,
created_at,
state,
updated_at
FROM ovh.dbaas_logs.operations
WHERE service_name = '{{ service_name }}' -- required
AND x_pagination_mode = '{{ x_pagination_mode }}'
;
```
</TabItem>
</Tabs>
