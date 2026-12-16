--- 
title: deposit_paid_bills_debts
hide_title: false
hide_table_of_contents: false
keywords:
  - deposit_paid_bills_debts
  - me
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the deposit_paid_bills_debts resource in the ovh me service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>deposit_paid_bills_debts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="deposit_paid_bills_debts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.me.deposit_paid_bills_debts" /></td></tr>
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
    <td><CopyableCode code="debt_id" /></td>
    <td><code>integer</code></td>
    <td> (wire: debtId)</td>
</tr>
<tr>
    <td><CopyableCode code="order_id" /></td>
    <td><code>integer</code></td>
    <td>The order the debt relates to (wire: orderId)</td>
</tr>
<tr>
    <td><CopyableCode code="amount" /></td>
    <td><code>object</code></td>
    <td>Original amount of the debt</td>
</tr>
<tr>
    <td><CopyableCode code="date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the debt was created on</td>
</tr>
<tr>
    <td><CopyableCode code="due_amount" /></td>
    <td><code>object</code></td>
    <td>Amount you still owe for that debt (wire: dueAmount)</td>
</tr>
<tr>
    <td><CopyableCode code="due_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>If specified, the debt will not be recovered before that date (wire: dueDate)</td>
</tr>
<tr>
    <td><CopyableCode code="pending_amount" /></td>
    <td><code>object</code></td>
    <td>Amount currently being processed (wire: pendingAmount)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Status of a debt (PAID, REFUNDED, TO_BE_PAID, UNMATURED, UNPAID, WRITE_OFF)</td>
</tr>
<tr>
    <td><CopyableCode code="todo_amount" /></td>
    <td><code>object</code></td>
    <td>Reserved amount awaiting payment (wire: todoAmount)</td>
</tr>
<tr>
    <td><CopyableCode code="unmatured_amount" /></td>
    <td><code>object</code></td>
    <td>Unmatured amount for deferred payment term (wire: unmaturedAmount)</td>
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
    <td><a href="#parameter-bill_id"><code>bill_id</code></a>, <a href="#parameter-deposit_id"><code>deposit_id</code></a></td>
    <td></td>
    <td>Get this object properties</td>
</tr>
<tr>
    <td><a href="#pay"><CopyableCode code="pay" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-billId"><code>billId</code></a>, <a href="#parameter-depositId"><code>depositId</code></a></td>
    <td></td>
    <td>Create an order in order to pay this order's debt</td>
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
<tr id="parameter-billId">
    <td><CopyableCode code="billId" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-bill_id">
    <td><CopyableCode code="bill_id" /></td>
    <td><code>string</code></td>
    <td> (wire: billId)</td>
</tr>
<tr id="parameter-depositId">
    <td><CopyableCode code="depositId" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-deposit_id">
    <td><CopyableCode code="deposit_id" /></td>
    <td><code>string</code></td>
    <td> (wire: depositId)</td>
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

Get this object properties

```sql
SELECT
debt_id,
order_id,
amount,
date,
due_amount,
due_date,
pending_amount,
status,
todo_amount,
unmatured_amount
FROM ovh.me.deposit_paid_bills_debts
WHERE bill_id = '{{ bill_id }}' -- required
AND deposit_id = '{{ deposit_id }}' -- required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="pay"
    values={[
        { label: 'pay', value: 'pay' }
    ]}
>
<TabItem value="pay">

Create an order in order to pay this order's debt

```sql
EXEC ovh.me.deposit_paid_bills_debts.pay 
@billId='{{ billId }}' --required, 
@depositId='{{ depositId }}' --required
;
```
</TabItem>
</Tabs>
