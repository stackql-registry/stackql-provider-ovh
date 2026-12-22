--- 
title: catalog_formatted_cloud_plans
hide_title: false
hide_table_of_contents: false
keywords:
  - catalog_formatted_cloud_plans
  - order
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the catalog_formatted_cloud_plans resource in the ovh order service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>catalog_formatted_cloud_plans</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="catalog_formatted_cloud_plans" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.order.catalog_formatted_cloud_plans" /></td></tr>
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
    <td><CopyableCode code="count" /></td>
    <td><code>integer</code></td>
    <td>Number of add-ons in this page</td>
</tr>
<tr>
    <td><CopyableCode code="pagination" /></td>
    <td><code>array</code></td>
    <td>List of the available page numbers</td>
</tr>
<tr>
    <td><CopyableCode code="plans" /></td>
    <td><code>array</code></td>
    <td>Add-ons of this page</td>
</tr>
<tr>
    <td><CopyableCode code="total" /></td>
    <td><code>integer</code></td>
    <td>Total number of add-ons matching the filters</td>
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
    <td><a href="#parameter-ovh_subsidiary"><code>ovh_subsidiary</code></a></td>
    <td><a href="#parameter-count"><code>count</code></a>, <a href="#parameter-families"><code>families</code></a>, <a href="#parameter-offset"><code>offset</code></a>, <a href="#parameter-plan_codes"><code>plan_codes</code></a></td>
    <td>Returns the add-ons a Public Cloud project is billed for, for a subsidiary, such as instances, databases, object and block storage or AI. Each add-on comes with its location variant, its billing and the price the website displays. The same price also comes over longer periods (per minute, per hour, per month at 730 hours), each under its own plan code, &lt;plan code&gt;@&lt;period&gt; for a converted one. Supports family and plan code filters and pagination. This catalog is named cloud in /order/catalog/list and in the catalog parameter of /order/catalog/plancodes/list and /order/catalog/tokens/*. /order/catalog/formatted/cloud is the deprecated Public Cloud catalog of the cart.</td>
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
<tr id="parameter-ovh_subsidiary">
    <td><CopyableCode code="ovh_subsidiary" /></td>
    <td><code>string</code></td>
    <td>OVHcloud subsidiary targeted (wire: ovhSubsidiary)</td>
</tr>
<tr id="parameter-count">
    <td><CopyableCode code="count" /></td>
    <td><code>integer</code></td>
    <td>Number of results per page. Defaults to 25.</td>
</tr>
<tr id="parameter-families">
    <td><CopyableCode code="families" /></td>
    <td><code>string</code></td>
    <td>Return only the add-ons of these families, comma-separated, case-insensitive (for example instance,databases)</td>
</tr>
<tr id="parameter-offset">
    <td><CopyableCode code="offset" /></td>
    <td><code>integer</code></td>
    <td>Offset of the first result returned, used with count for pagination</td>
</tr>
<tr id="parameter-plan_codes">
    <td><CopyableCode code="plan_codes" /></td>
    <td><code>string</code></td>
    <td>Return only the add-ons with these plan codes, comma-separated (for example b3-8.consumption) (wire: planCodes)</td>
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

Returns the add-ons a Public Cloud project is billed for, for a subsidiary, such as instances, databases, object and block storage or AI. Each add-on comes with its location variant, its billing and the price the website displays. The same price also comes over longer periods (per minute, per hour, per month at 730 hours), each under its own plan code, &lt;plan code&gt;@&lt;period&gt; for a converted one. Supports family and plan code filters and pagination. This catalog is named cloud in /order/catalog/list and in the catalog parameter of /order/catalog/plancodes/list and /order/catalog/tokens/*. /order/catalog/formatted/cloud is the deprecated Public Cloud catalog of the cart.

```sql
SELECT
count,
pagination,
plans,
total
FROM ovh.order.catalog_formatted_cloud_plans
WHERE ovh_subsidiary = '{{ ovh_subsidiary }}' -- required
AND count = '{{ count }}'
AND families = '{{ families }}'
AND offset = '{{ offset }}'
AND plan_codes = '{{ plan_codes }}'
;
```
</TabItem>
</Tabs>
