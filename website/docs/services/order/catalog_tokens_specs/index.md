--- 
title: catalog_tokens_specs
hide_title: false
hide_table_of_contents: false
keywords:
  - catalog_tokens_specs
  - order
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the catalog_tokens_specs resource in the ovh order service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>catalog_tokens_specs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="catalog_tokens_specs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.order.catalog_tokens_specs" /></td></tr>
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

Specification tokens of a plan, grouped by specification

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
    <td><CopyableCode code="invoice_name" /></td>
    <td><code>string</code></td>
    <td>Invoice name of the plan (wire: invoiceName)</td>
</tr>
<tr>
    <td><CopyableCode code="plan_code" /></td>
    <td><code>string</code></td>
    <td>Plan code in the order catalog (wire: planCode)</td>
</tr>
<tr>
    <td><CopyableCode code="specs" /></td>
    <td><code>array</code></td>
    <td>Specifications of the plan with their tokens. When empty, the plan has no technical data.</td>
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
    <td><a href="#parameter-catalog"><code>catalog</code></a>, <a href="#parameter-ovh_subsidiary"><code>ovh_subsidiary</code></a></td>
    <td><a href="#parameter-plan_codes"><code>plan_codes</code></a>, <a href="#parameter-range"><code>range</code></a></td>
    <td>Returns the specifications of the given plans of a formatted public catalog, as the website's content tokens &#91;&lt;catalog&gt;:&lt;plan&gt;:specs:&lt;spec&gt;:&lt;token&gt;&#93; write them for the subsidiary. They are grouped by specification (cpu, memory, storage, bandwidth, vrack, gpu). A plan without technical data has no specification. Unknown plan codes are left out. The eco servers that are sold out or coming soon are served too. With range, it returns the cheapest orderable plan of the range instead (eco).</td>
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
<tr id="parameter-catalog">
    <td><CopyableCode code="catalog" /></td>
    <td><code>string</code></td>
    <td>Name of the formatted catalog, as /order/catalog/list lists it (for example webHosting)</td>
</tr>
<tr id="parameter-ovh_subsidiary">
    <td><CopyableCode code="ovh_subsidiary" /></td>
    <td><code>string</code></td>
    <td>OVHcloud subsidiary targeted (wire: ovhSubsidiary)</td>
</tr>
<tr id="parameter-plan_codes">
    <td><CopyableCode code="plan_codes" /></td>
    <td><code>string</code></td>
    <td>Plan codes of the plans, comma-separated (for example 24rise01-v2,24rise02-v2). Required when range is omitted. (wire: planCodes)</td>
</tr>
<tr id="parameter-range">
    <td><CopyableCode code="range" /></td>
    <td><code>string</code></td>
    <td>Commercial range whose cheapest orderable plan is returned, case-insensitive (for example kimsufi, rise), for the catalogs that have ranges. With planCodes, the cheapest orderable of these plans in the range. Required when planCodes is omitted.</td>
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

Returns the specifications of the given plans of a formatted public catalog, as the website's content tokens [&lt;catalog&gt;:&lt;plan&gt;:specs:&lt;spec&gt;:&lt;token&gt;] write them for the subsidiary. They are grouped by specification (cpu, memory, storage, bandwidth, vrack, gpu). A plan without technical data has no specification. Unknown plan codes are left out. The eco servers that are sold out or coming soon are served too. With range, it returns the cheapest orderable plan of the range instead (eco).

```sql
SELECT
invoice_name,
plan_code,
specs
FROM ovh.order.catalog_tokens_specs
WHERE catalog = '{{ catalog }}' -- required
AND ovh_subsidiary = '{{ ovh_subsidiary }}' -- required
AND plan_codes = '{{ plan_codes }}'
AND range = '{{ range }}'
;
```
</TabItem>
</Tabs>
