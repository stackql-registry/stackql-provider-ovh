--- 
title: reverse_bill_details
hide_title: false
hide_table_of_contents: false
keywords:
  - reverse_bill_details
  - me
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the reverse_bill_details resource in the ovh me service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>reverse_bill_details</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="reverse_bill_details" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.me.reverse_bill_details" /></td></tr>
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
    <td><CopyableCode code="reverse_bill_detail_id" /></td>
    <td><code>string</code></td>
    <td> (wire: reverseBillDetailId)</td>
</tr>
<tr>
    <td><CopyableCode code="reverse_bill_id" /></td>
    <td><code>string</code></td>
    <td> (wire: reverseBillId)</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="quantity" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="reference" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="total_price" /></td>
    <td><code>object</code></td>
    <td>Price with its currency and textual representation (wire: totalPrice)</td>
</tr>
<tr>
    <td><CopyableCode code="unit_price" /></td>
    <td><code>object</code></td>
    <td>Price with its currency and textual representation (wire: unitPrice)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Information about withdrawal entry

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
    <td><CopyableCode code="reverse_bill_detail_id" /></td>
    <td><code>string</code></td>
    <td> (wire: reverseBillDetailId)</td>
</tr>
<tr>
    <td><CopyableCode code="reverse_bill_id" /></td>
    <td><code>string</code></td>
    <td> (wire: reverseBillId)</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="quantity" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="reference" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="total_price" /></td>
    <td><code>object</code></td>
    <td>Price with its currency and textual representation (wire: totalPrice)</td>
</tr>
<tr>
    <td><CopyableCode code="unit_price" /></td>
    <td><code>object</code></td>
    <td>Price with its currency and textual representation (wire: unitPrice)</td>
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
    <td><a href="#parameter-reverse_bill_detail_id"><code>reverse_bill_detail_id</code></a>, <a href="#parameter-reverse_bill_id"><code>reverse_bill_id</code></a></td>
    <td></td>
    <td>Get this object properties</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-reverse_bill_id"><code>reverse_bill_id</code></a></td>
    <td><a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>Give access to all entries of this withdrawal</td>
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
<tr id="parameter-reverse_bill_detail_id">
    <td><CopyableCode code="reverse_bill_detail_id" /></td>
    <td><code>string</code></td>
    <td> (wire: reverseBillDetailId)</td>
</tr>
<tr id="parameter-reverse_bill_id">
    <td><CopyableCode code="reverse_bill_id" /></td>
    <td><code>string</code></td>
    <td> (wire: reverseBillId)</td>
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
reverse_bill_detail_id,
reverse_bill_id,
description,
domain,
quantity,
reference,
total_price,
unit_price
FROM ovh.me.reverse_bill_details
WHERE reverse_bill_detail_id = '{{ reverse_bill_detail_id }}' -- required
AND reverse_bill_id = '{{ reverse_bill_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

Give access to all entries of this withdrawal

```sql
SELECT
reverse_bill_detail_id,
reverse_bill_id,
description,
domain,
quantity,
reference,
total_price,
unit_price
FROM ovh.me.reverse_bill_details
WHERE reverse_bill_id = '{{ reverse_bill_id }}' -- required
AND x_pagination_mode = '{{ x_pagination_mode }}'
;
```
</TabItem>
</Tabs>
