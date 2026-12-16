--- 
title: location_stock_zpools
hide_title: false
hide_table_of_contents: false
keywords:
  - location_stock_zpools
  - dedicated_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the location_stock_zpools resource in the ovh dedicated_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>location_stock_zpools</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="location_stock_zpools" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.dedicated_cloud.location_stock_zpools" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

Zpool and their availability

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
    <td><CopyableCode code="minimum_availability" /></td>
    <td><code>string</code></td>
    <td>Minimum accepted available zpools (wire: minimumAvailability)</td>
</tr>
<tr>
    <td><CopyableCode code="profile" /></td>
    <td><code>string</code></td>
    <td>Reference of zpool</td>
</tr>
<tr>
    <td><CopyableCode code="real_count" /></td>
    <td><code>integer</code></td>
    <td>Available zpools (wire: realCount)</td>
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
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-pcc_zone"><code>pcc_zone</code></a></td>
    <td><a href="#parameter-profile_filter"><code>profile_filter</code></a></td>
    <td>List datastore stock. Returns the available datastores per profile in the hosting location. Filter by profile with `profileFilter`.</td>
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
<tr id="parameter-pcc_zone">
    <td><CopyableCode code="pcc_zone" /></td>
    <td><code>string</code></td>
    <td>Name of pccZone (wire: pccZone)</td>
</tr>
<tr id="parameter-profile_filter">
    <td><CopyableCode code="profile_filter" /></td>
    <td><code>string</code></td>
    <td>Profile filter (wire: profileFilter)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

List datastore stock. Returns the available datastores per profile in the hosting location. Filter by profile with `profileFilter`.

```sql
SELECT
minimum_availability,
profile,
real_count
FROM ovh.dedicated_cloud.location_stock_zpools
WHERE pcc_zone = '{{ pcc_zone }}' -- required
AND profile_filter = '{{ profile_filter }}'
;
```
</TabItem>
</Tabs>
