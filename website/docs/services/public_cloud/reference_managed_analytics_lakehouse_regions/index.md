--- 
title: reference_managed_analytics_lakehouse_regions
hide_title: false
hide_table_of_contents: false
keywords:
  - reference_managed_analytics_lakehouse_regions
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the reference_managed_analytics_lakehouse_regions resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>reference_managed_analytics_lakehouse_regions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="reference_managed_analytics_lakehouse_regions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.reference_managed_analytics_lakehouse_regions" /></td></tr>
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
    <td>Name of the region, the value to use as a lakehouse region (eu-west-par, eu-west-poc)</td>
</tr>
<tr>
    <td><CopyableCode code="compute_pool_quota" /></td>
    <td><code>integer</code></td>
    <td>Maximum compute units of a DEDICATED Compute Pool in the region. Null when not limited. (wire: computePoolQuota)</td>
</tr>
<tr>
    <td><CopyableCode code="compute_pool_sizes" /></td>
    <td><code>array</code></td>
    <td>Sizes a DEDICATED Compute Pool can use in the region, with the compute units of each. Empty when the region offers no DEDICATED tier. (wire: computePoolSizes)</td>
</tr>
<tr>
    <td><CopyableCode code="compute_pool_tiers" /></td>
    <td><code>array</code></td>
    <td>Compute Pool tiers offered in the region. SHARED is always offered. (wire: computePoolTiers)</td>
</tr>
<tr>
    <td><CopyableCode code="ip_restrictions" /></td>
    <td><code>boolean</code></td>
    <td>Whether lakehouses of the region can restrict the source addresses allowed to reach them. When false, an allowlist cannot be enabled or widened. Disabling or narrowing one is always possible. (wire: ipRestrictions)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Whether you can create a lakehouse in the region now (AVAILABLE, UNAVAILABLE)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

What a region offers to lakehouses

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
    <td>Name of the region, the value to use as a lakehouse region (eu-west-par, eu-west-poc)</td>
</tr>
<tr>
    <td><CopyableCode code="compute_pool_quota" /></td>
    <td><code>integer</code></td>
    <td>Maximum compute units of a DEDICATED Compute Pool in the region. Null when not limited. (wire: computePoolQuota)</td>
</tr>
<tr>
    <td><CopyableCode code="compute_pool_sizes" /></td>
    <td><code>array</code></td>
    <td>Sizes a DEDICATED Compute Pool can use in the region, with the compute units of each. Empty when the region offers no DEDICATED tier. (wire: computePoolSizes)</td>
</tr>
<tr>
    <td><CopyableCode code="compute_pool_tiers" /></td>
    <td><code>array</code></td>
    <td>Compute Pool tiers offered in the region. SHARED is always offered. (wire: computePoolTiers)</td>
</tr>
<tr>
    <td><CopyableCode code="ip_restrictions" /></td>
    <td><code>boolean</code></td>
    <td>Whether lakehouses of the region can restrict the source addresses allowed to reach them. When false, an allowlist cannot be enabled or widened. Disabling or narrowing one is always possible. (wire: ipRestrictions)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Whether you can create a lakehouse in the region now (AVAILABLE, UNAVAILABLE)</td>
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
    <td><a href="#parameter-region_name"><code>region_name</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Get a region where you can create a lakehouse (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>List the regions where you can create a lakehouse (Alpha version)</td>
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
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
</tr>
<tr id="parameter-region_name">
    <td><CopyableCode code="region_name" /></td>
    <td><code>string</code></td>
    <td>Region name (wire: regionName)</td>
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

Get a region where you can create a lakehouse (Alpha version)

```sql
SELECT
name,
compute_pool_quota,
compute_pool_sizes,
compute_pool_tiers,
ip_restrictions,
status
FROM ovh.public_cloud.reference_managed_analytics_lakehouse_regions
WHERE region_name = '{{ region_name }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

List the regions where you can create a lakehouse (Alpha version)

```sql
SELECT
name,
compute_pool_quota,
compute_pool_sizes,
compute_pool_tiers,
ip_restrictions,
status
FROM ovh.public_cloud.reference_managed_analytics_lakehouse_regions
WHERE project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
AND x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
;
```
</TabItem>
</Tabs>
