--- 
title: domain_network_acls
hide_title: false
hide_table_of_contents: false
keywords:
  - domain_network_acls
  - private_vcfaas
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the domain_network_acls resource in the ovh private_vcfaas service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>domain_network_acls</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="domain_network_acls" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.private_vcfaas.domain_network_acls" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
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
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>What is currently applied on the gateways of the workload domain (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Asynchronous tasks running on this network ACL. Follow a task through its link until its status is `DONE` or `ERROR`. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Reflects the readiness of the network ACL. A new target specification is accepted only in `READY` status. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>What the customer asked for the network ACL. `currentState` catches up with it once the running task is `DONE`. (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date and time this resource was last modified (wire: updatedAt)</td>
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
    <td><a href="#parameter-domain_id"><code>domain_id</code></a></td>
    <td></td>
    <td>The network ACL lists the IPv4 networks allowed to reach the vCenter and the NSX of the workload domain through its gateways, over HTTPS only. Each rule targets the public gateway (`PUBLIC`) or the private gateways serving some clusters (`CLUSTERS`). A private gateway that no rule targets serves its whole vRack subnet. When the list is empty, no network is allowed on the public gateway. Returns the list as applied and as requested. (Beta version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-domain_id"><code>domain_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Replaces the rules of the network ACL: each rule allows an IPv4 network to reach the vCenter and the NSX of the workload domain over HTTPS only. A rule targets the public gateway (`PUBLIC`) or the private gateways serving the clusters it lists (`CLUSTERS`). A rule left out of the list is removed: to add or remove one rule, read the list, change it and send it back entire. When the list is empty, no network is allowed on the public gateway. A private gateway that no rule targets serves its whole vRack subnet. A `PUBLIC` network lies outside 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16, and they cover at most 2048 addresses in total. Accepted only when the network ACL is `READY`, then applied asynchronously by one task listed in `currentTasks`: `currentState` catches up with `targetSpec`. (Beta version)</td>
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
<tr id="parameter-domain_id">
    <td><CopyableCode code="domain_id" /></td>
    <td><code>string</code></td>
    <td>Domain ID (wire: domainId)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

The network ACL lists the IPv4 networks allowed to reach the vCenter and the NSX of the workload domain through its gateways, over HTTPS only. Each rule targets the public gateway (`PUBLIC`) or the private gateways serving some clusters (`CLUSTERS`). A private gateway that no rule targets serves its whole vRack subnet. When the list is empty, no network is allowed on the public gateway. Returns the list as applied and as requested. (Beta version)

```sql
SELECT
current_state,
current_tasks,
resource_status,
target_spec,
updated_at
FROM ovh.private_vcfaas.domain_network_acls
WHERE domain_id = '{{ domain_id }}' -- required
;
```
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

Replaces the rules of the network ACL: each rule allows an IPv4 network to reach the vCenter and the NSX of the workload domain over HTTPS only. A rule targets the public gateway (`PUBLIC`) or the private gateways serving the clusters it lists (`CLUSTERS`). A rule left out of the list is removed: to add or remove one rule, read the list, change it and send it back entire. When the list is empty, no network is allowed on the public gateway. A private gateway that no rule targets serves its whole vRack subnet. A `PUBLIC` network lies outside 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16, and they cover at most 2048 addresses in total. Accepted only when the network ACL is `READY`, then applied asynchronously by one task listed in `currentTasks`: `currentState` catches up with `targetSpec`. (Beta version)

```sql
REPLACE ovh.private_vcfaas.domain_network_acls
SET 
target_spec = '{{ target_spec }}'
WHERE 
domain_id = '{{ domain_id }}' --required
AND target_spec = '{{ target_spec }}' --required
RETURNING
current_state,
current_tasks,
resource_status,
target_spec,
updated_at;
```
</TabItem>
</Tabs>
