--- 
title: horizon_views
hide_title: false
hide_table_of_contents: false
keywords:
  - horizon_views
  - horizon_view
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the horizon_views resource in the ovh horizon_view service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>horizon_views</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="horizon_views" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.horizon_view.horizon_views" /></td></tr>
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
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the datacenter</td>
</tr>
<tr>
    <td><CopyableCode code="customer_interco_vlan_id" /></td>
    <td><code>integer</code></td>
    <td>Customer interco vlan allows you to communicate between your private infrastructure and your CDI infrastructure throw the vrack. (wire: customerIntercoVlanId)</td>
</tr>
<tr>
    <td><CopyableCode code="datacenter_id" /></td>
    <td><code>integer</code></td>
    <td>Datacenter ids (wire: datacenterId)</td>
</tr>
<tr>
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>Domain of your Horizon (wire: serviceName)</td>
</tr>
<tr>
    <td><CopyableCode code="active_directory_ip" /></td>
    <td><code>string (ipv4)</code></td>
    <td>IP of the VDI Active Directory (example: 192.0.2.0) (wire: activeDirectoryIP)</td>
</tr>
<tr>
    <td><CopyableCode code="admin_domain" /></td>
    <td><code>string</code></td>
    <td>Domain of the admin infrastructure (wire: adminDomain)</td>
</tr>
<tr>
    <td><CopyableCode code="admin_network_next_hop" /></td>
    <td><code>string</code></td>
    <td>Next hop to contact the private admin network (wire: adminNetworkNextHop)</td>
</tr>
<tr>
    <td><CopyableCode code="admin_private_network" /></td>
    <td><code>string (ip-block)</code></td>
    <td>Private network of the admin infrastructure (example: 192.0.2.0/24) (wire: adminPrivateNetwork)</td>
</tr>
<tr>
    <td><CopyableCode code="customer_interco_ip" /></td>
    <td><code>string (ipv4)</code></td>
    <td>Customer interco IP allows you to communicate between your private infrastructure and your CDI infrastructure throw the vrack. (example: 192.0.2.0) (wire: customerIntercoIP)</td>
</tr>
<tr>
    <td><CopyableCode code="customer_interco_mask" /></td>
    <td><code>string (ipv4)</code></td>
    <td>Customer interco netmask allows you to communicate between your private infrastructure and your CDI infrastructure throw the vrack. (example: 192.0.2.0) (wire: customerIntercoMask)</td>
</tr>
<tr>
    <td><CopyableCode code="iam" /></td>
    <td><code>object</code></td>
    <td>IAM resource metadata</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Cloud Desktop Infrastructure Datacenter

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
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Name of the datacenter</td>
</tr>
<tr>
    <td><CopyableCode code="customer_interco_vlan_id" /></td>
    <td><code>integer</code></td>
    <td>Customer interco vlan allows you to communicate between your private infrastructure and your CDI infrastructure throw the vrack. (wire: customerIntercoVlanId)</td>
</tr>
<tr>
    <td><CopyableCode code="datacenter_id" /></td>
    <td><code>integer</code></td>
    <td>Datacenter ids (wire: datacenterId)</td>
</tr>
<tr>
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>Domain of your Horizon (wire: serviceName)</td>
</tr>
<tr>
    <td><CopyableCode code="active_directory_ip" /></td>
    <td><code>string (ipv4)</code></td>
    <td>IP of the VDI Active Directory (example: 192.0.2.0) (wire: activeDirectoryIP)</td>
</tr>
<tr>
    <td><CopyableCode code="admin_domain" /></td>
    <td><code>string</code></td>
    <td>Domain of the admin infrastructure (wire: adminDomain)</td>
</tr>
<tr>
    <td><CopyableCode code="admin_network_next_hop" /></td>
    <td><code>string</code></td>
    <td>Next hop to contact the private admin network (wire: adminNetworkNextHop)</td>
</tr>
<tr>
    <td><CopyableCode code="admin_private_network" /></td>
    <td><code>string (ip-block)</code></td>
    <td>Private network of the admin infrastructure (example: 192.0.2.0/24) (wire: adminPrivateNetwork)</td>
</tr>
<tr>
    <td><CopyableCode code="customer_interco_ip" /></td>
    <td><code>string (ipv4)</code></td>
    <td>Customer interco IP allows you to communicate between your private infrastructure and your CDI infrastructure throw the vrack. (example: 192.0.2.0) (wire: customerIntercoIP)</td>
</tr>
<tr>
    <td><CopyableCode code="customer_interco_mask" /></td>
    <td><code>string (ipv4)</code></td>
    <td>Customer interco netmask allows you to communicate between your private infrastructure and your CDI infrastructure throw the vrack. (example: 192.0.2.0) (wire: customerIntercoMask)</td>
</tr>
<tr>
    <td><CopyableCode code="iam" /></td>
    <td><code>object</code></td>
    <td>IAM resource metadata</td>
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
    <td><a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get this object properties</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-iam_tags"><code>iam_tags</code></a>, <a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>Horizon View as a Service</td>
</tr>
<tr>
    <td><a href="#confirm_termination"><CopyableCode code="confirm_termination" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-serviceName"><code>serviceName</code></a>, <a href="#parameter-token"><code>token</code></a></td>
    <td></td>
    <td>Confirm service termination. Terminates the service with the token sent by email to the admin contact. A reason, a future use and a comment can be given.</td>
</tr>
<tr>
    <td><a href="#terminate"><CopyableCode code="terminate" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-serviceName"><code>serviceName</code></a></td>
    <td></td>
    <td>Request service termination. Starts the termination of the service. The admin contact receives a token by email, to confirm with the `confirmTermination` call.</td>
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
<tr id="parameter-serviceName">
    <td><CopyableCode code="serviceName" /></td>
    <td><code>string</code></td>
    <td>Domain of the service</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>Domain of the service (wire: serviceName)</td>
</tr>
<tr id="parameter-iam_tags">
    <td><CopyableCode code="iam_tags" /></td>
    <td><code>object</code></td>
    <td>Filter resources on IAM tags (wire: iamTags)</td>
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

Get this object properties

```sql
SELECT
name,
customer_interco_vlan_id,
datacenter_id,
service_name,
active_directory_ip,
admin_domain,
admin_network_next_hop,
admin_private_network,
customer_interco_ip,
customer_interco_mask,
iam
FROM ovh.horizon_view.horizon_views
WHERE service_name = '{{ service_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

Horizon View as a Service

```sql
SELECT
name,
customer_interco_vlan_id,
datacenter_id,
service_name,
active_directory_ip,
admin_domain,
admin_network_next_hop,
admin_private_network,
customer_interco_ip,
customer_interco_mask,
iam
FROM ovh.horizon_view.horizon_views
WHERE iam_tags = '{{ iam_tags }}'
AND x_pagination_mode = '{{ x_pagination_mode }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="confirm_termination"
    values={[
        { label: 'confirm_termination', value: 'confirm_termination' },
        { label: 'terminate', value: 'terminate' }
    ]}
>
<TabItem value="confirm_termination">

Confirm service termination. Terminates the service with the token sent by email to the admin contact. A reason, a future use and a comment can be given.

```sql
EXEC ovh.horizon_view.horizon_views.confirm_termination 
@serviceName='{{ serviceName }}' --required 
@@json=
'{
"commentary": "{{ commentary }}", 
"futureUse": "{{ futureUse }}", 
"reason": "{{ reason }}", 
"token": "{{ token }}"
}'
;
```
</TabItem>
<TabItem value="terminate">

Request service termination. Starts the termination of the service. The admin contact receives a token by email, to confirm with the `confirmTermination` call.

```sql
EXEC ovh.horizon_view.horizon_views.terminate 
@serviceName='{{ serviceName }}' --required
;
```
</TabItem>
</Tabs>
