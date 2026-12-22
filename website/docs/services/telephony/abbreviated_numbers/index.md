--- 
title: abbreviated_numbers
hide_title: false
hide_table_of_contents: false
keywords:
  - abbreviated_numbers
  - telephony
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the abbreviated_numbers resource in the ovh telephony service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>abbreviated_numbers</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="abbreviated_numbers" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.telephony.abbreviated_numbers" /></td></tr>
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
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="abbreviated_number" /></td>
    <td><code>integer</code></td>
    <td>The abbreviated number which must start with "7" and must have a length of 3 or 4 digits (wire: abbreviatedNumber)</td>
</tr>
<tr>
    <td><CopyableCode code="destination_number" /></td>
    <td><code>string (phone-number)</code></td>
    <td>The destination of the abbreviated number (wire: destinationNumber)</td>
</tr>
<tr>
    <td><CopyableCode code="surname" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Abbreviated number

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
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="abbreviated_number" /></td>
    <td><code>integer</code></td>
    <td>The abbreviated number which must start with "7" and must have a length of 3 or 4 digits (wire: abbreviatedNumber)</td>
</tr>
<tr>
    <td><CopyableCode code="destination_number" /></td>
    <td><code>string (phone-number)</code></td>
    <td>The destination of the abbreviated number (wire: destinationNumber)</td>
</tr>
<tr>
    <td><CopyableCode code="surname" /></td>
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
    <td><a href="#parameter-abbreviated_number"><code>abbreviated_number</code></a>, <a href="#parameter-billing_account"><code>billing_account</code></a></td>
    <td></td>
    <td>Get a speed dial number. Returns the speed dial number of the billing account: short code, destination number, name and surname. The short code starts with 7.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a></td>
    <td><a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List speed dial numbers. Returns the speed dial numbers shared by all the lines of the billing account. A speed dial number is a short code for a number.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-abbreviated_number"><code>abbreviated_number</code></a>, <a href="#parameter-destination_number"><code>destination_number</code></a>, <a href="#parameter-name"><code>name</code></a>, <a href="#parameter-surname"><code>surname</code></a></td>
    <td></td>
    <td>Create a speed dial number. Creates a speed dial number shared by all the lines of the billing account. The short code starts with 7 and has 3 or 4 digits.</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-abbreviated_number"><code>abbreviated_number</code></a>, <a href="#parameter-billing_account"><code>billing_account</code></a></td>
    <td></td>
    <td>Update a speed dial number. Updates the speed dial number of the billing account: destination number, name and surname. The short code starts with 7 and has 3 or 4 digits.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-abbreviated_number"><code>abbreviated_number</code></a>, <a href="#parameter-billing_account"><code>billing_account</code></a></td>
    <td></td>
    <td>Delete a speed dial number. Deletes the speed dial number of the billing account. Its short code no longer calls the destination number from the lines.</td>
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
<tr id="parameter-abbreviated_number">
    <td><CopyableCode code="abbreviated_number" /></td>
    <td><code>integer</code></td>
    <td>The abbreviated number which must start with "7" and must have a length of 3 or 4 digits (wire: abbreviatedNumber)</td>
</tr>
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

Get a speed dial number. Returns the speed dial number of the billing account: short code, destination number, name and surname. The short code starts with 7.

```sql
SELECT
name,
abbreviated_number,
destination_number,
surname
FROM ovh.telephony.abbreviated_numbers
WHERE abbreviated_number = '{{ abbreviated_number }}' -- required
AND billing_account = '{{ billing_account }}' -- required
;
```
</TabItem>
<TabItem value="list">

List speed dial numbers. Returns the speed dial numbers shared by all the lines of the billing account. A speed dial number is a short code for a number.

```sql
SELECT
name,
abbreviated_number,
destination_number,
surname
FROM ovh.telephony.abbreviated_numbers
WHERE billing_account = '{{ billing_account }}' -- required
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

Create a speed dial number. Creates a speed dial number shared by all the lines of the billing account. The short code starts with 7 and has 3 or 4 digits.

```sql
INSERT INTO ovh.telephony.abbreviated_numbers (
abbreviated_number,
destination_number,
name,
surname,
billing_account
)
SELECT 
{{ abbreviated_number }} /* required */,
'{{ destination_number }}' /* required */,
'{{ name }}' /* required */,
'{{ surname }}' /* required */,
'{{ billing_account }}'
RETURNING
name,
abbreviated_number,
destination_number,
surname
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: abbreviated_numbers
  props:
    - name: billing_account
      value: "{{ billing_account }}"
      description: Required parameter for the abbreviated_numbers resource.
    - name: abbreviated_number
      value: {{ abbreviated_number }}
      description: |
        The abbreviated number which must start with "7" and must have a length of 3 or 4 digits
    - name: destination_number
      value: "{{ destination_number }}"
      description: |
        The destination of the abbreviated number
    - name: name
      value: "{{ name }}"
    - name: surname
      value: "{{ surname }}"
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

Update a speed dial number. Updates the speed dial number of the billing account: destination number, name and surname. The short code starts with 7 and has 3 or 4 digits.

```sql
REPLACE ovh.telephony.abbreviated_numbers
SET 
destination_number = '{{ destination_number }}',
name = '{{ name }}',
surname = '{{ surname }}'
WHERE 
abbreviated_number = '{{ abbreviated_number }}' --required
AND billing_account = '{{ billing_account }}' --required;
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

Delete a speed dial number. Deletes the speed dial number of the billing account. Its short code no longer calls the destination number from the lines.

```sql
DELETE FROM ovh.telephony.abbreviated_numbers
WHERE abbreviated_number = '{{ abbreviated_number }}' --required
AND billing_account = '{{ billing_account }}' --required
;
```
</TabItem>
</Tabs>
