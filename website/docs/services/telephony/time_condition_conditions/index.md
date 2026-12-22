--- 
title: time_condition_conditions
hide_title: false
hide_table_of_contents: false
keywords:
  - time_condition_conditions
  - telephony
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the time_condition_conditions resource in the ovh telephony service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>time_condition_conditions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="time_condition_conditions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.telephony.time_condition_conditions" /></td></tr>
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
    <td><CopyableCode code="id" /></td>
    <td><code>integer</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="day" /></td>
    <td><code>string</code></td>
    <td>Day of the time condition (friday, holiday, monday, saturday, sunday, thursday, tuesday, wednesday)</td>
</tr>
<tr>
    <td><CopyableCode code="hour_begin" /></td>
    <td><code>string</code></td>
    <td> (wire: hourBegin)</td>
</tr>
<tr>
    <td><CopyableCode code="hour_end" /></td>
    <td><code>string</code></td>
    <td> (wire: hourEnd)</td>
</tr>
<tr>
    <td><CopyableCode code="policy" /></td>
    <td><code>string</code></td>
    <td>Policy of the time condition (available, slot1, slot2, slot3)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Time conditions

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
    <td><CopyableCode code="id" /></td>
    <td><code>integer</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="day" /></td>
    <td><code>string</code></td>
    <td>Day of the time condition (friday, holiday, monday, saturday, sunday, thursday, tuesday, wednesday)</td>
</tr>
<tr>
    <td><CopyableCode code="hour_begin" /></td>
    <td><code>string</code></td>
    <td> (wire: hourBegin)</td>
</tr>
<tr>
    <td><CopyableCode code="hour_end" /></td>
    <td><code>string</code></td>
    <td> (wire: hourEnd)</td>
</tr>
<tr>
    <td><CopyableCode code="policy" /></td>
    <td><code>string</code></td>
    <td>Policy of the time condition (available, slot1, slot2, slot3)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td></td>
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
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-id"><code>id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get a time condition. Returns the time condition: day, start and end hours (hhmm), status, and the routing policy applied during the time slot.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List time conditions. Returns the identifiers of the time conditions of the service. A time condition routes calls by time slot.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-day"><code>day</code></a>, <a href="#parameter-hour_begin"><code>hour_begin</code></a>, <a href="#parameter-hour_end"><code>hour_end</code></a>, <a href="#parameter-policy"><code>policy</code></a></td>
    <td></td>
    <td>Create a time condition. Creates a time condition: a day (or holiday), start and end hours in hhmm format, and the routing policy to apply during that time slot.</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-id"><code>id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Update a time condition. Updates the day, the start and end hours (hhmm), the status and the routing policy (slot1, slot2, slot3 or available) of the time condition.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-id"><code>id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Delete a time condition. Deletes the time condition. Calls received during its time slot are no longer routed by its policy.</td>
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
<tr id="parameter-billing_account">
    <td><CopyableCode code="billing_account" /></td>
    <td><code>string</code></td>
    <td>The name of your billingAccount (wire: billingAccount)</td>
</tr>
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>integer</code></td>
    <td>Id of the object</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td> (wire: serviceName)</td>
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

Get a time condition. Returns the time condition: day, start and end hours (hhmm), status, and the routing policy applied during the time slot.

```sql
SELECT
id,
day,
hour_begin,
hour_end,
policy,
status
FROM ovh.telephony.time_condition_conditions
WHERE billing_account = '{{ billing_account }}' -- required
AND id = '{{ id }}' -- required
AND service_name = '{{ service_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

List time conditions. Returns the identifiers of the time conditions of the service. A time condition routes calls by time slot.

```sql
SELECT
id,
day,
hour_begin,
hour_end,
policy,
status
FROM ovh.telephony.time_condition_conditions
WHERE billing_account = '{{ billing_account }}' -- required
AND service_name = '{{ service_name }}' -- required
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

Create a time condition. Creates a time condition: a day (or holiday), start and end hours in hhmm format, and the routing policy to apply during that time slot.

```sql
INSERT INTO ovh.telephony.time_condition_conditions (
day,
hour_begin,
hour_end,
policy,
billing_account,
service_name
)
SELECT 
'{{ day }}' /* required */,
'{{ hour_begin }}' /* required */,
'{{ hour_end }}' /* required */,
'{{ policy }}' /* required */,
'{{ billing_account }}',
'{{ service_name }}'
RETURNING
id,
day,
hour_begin,
hour_end,
policy,
status
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: time_condition_conditions
  props:
    - name: billing_account
      value: "{{ billing_account }}"
      description: Required parameter for the time_condition_conditions resource.
    - name: service_name
      value: "{{ service_name }}"
      description: Required parameter for the time_condition_conditions resource.
    - name: day
      value: "{{ day }}"
      description: |
        Day of the time condition
      valid_values: ['friday', 'holiday', 'monday', 'saturday', 'sunday', 'thursday', 'tuesday', 'wednesday']
    - name: hour_begin
      value: "{{ hour_begin }}"
      description: |
        The hour where the time condition begins (format : hhmm)
    - name: hour_end
      value: "{{ hour_end }}"
      description: |
        The hour where the time condition ends (format : hhmm)
    - name: policy
      value: "{{ policy }}"
      description: |
        Policy of the time condition
      valid_values: ['available', 'slot1', 'slot2', 'slot3']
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

Update a time condition. Updates the day, the start and end hours (hhmm), the status and the routing policy (slot1, slot2, slot3 or available) of the time condition.

```sql
REPLACE ovh.telephony.time_condition_conditions
SET 
day = '{{ day }}',
hour_begin = '{{ hour_begin }}',
hour_end = '{{ hour_end }}',
policy = '{{ policy }}',
status = '{{ status }}'
WHERE 
billing_account = '{{ billing_account }}' --required
AND id = '{{ id }}' --required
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

Delete a time condition. Deletes the time condition. Calls received during its time slot are no longer routed by its policy.

```sql
DELETE FROM ovh.telephony.time_condition_conditions
WHERE billing_account = '{{ billing_account }}' --required
AND id = '{{ id }}' --required
AND service_name = '{{ service_name }}' --required
;
```
</TabItem>
</Tabs>
