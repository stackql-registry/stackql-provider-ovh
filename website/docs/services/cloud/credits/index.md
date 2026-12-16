--- 
title: credits
hide_title: false
hide_table_of_contents: false
keywords:
  - credits
  - cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the credits resource in the ovh cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>credits</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="credits" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.cloud.credits" /></td></tr>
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
    <td>Credit id</td>
</tr>
<tr>
    <td><CopyableCode code="available_credit" /></td>
    <td><code>object</code></td>
    <td>Available credit</td>
</tr>
<tr>
    <td><CopyableCode code="bill" /></td>
    <td><code>string</code></td>
    <td>Credit bill id</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td>Credit description</td>
</tr>
<tr>
    <td><CopyableCode code="products" /></td>
    <td><code>array</code></td>
    <td>Use credits on following products</td>
</tr>
<tr>
    <td><CopyableCode code="total_credit" /></td>
    <td><code>object</code></td>
    <td>Total credit</td>
</tr>
<tr>
    <td><CopyableCode code="used_credit" /></td>
    <td><code>object</code></td>
    <td>Used credit</td>
</tr>
<tr>
    <td><CopyableCode code="validity" /></td>
    <td><code>object</code></td>
    <td>Credit validity</td>
</tr>
<tr>
    <td><CopyableCode code="voucher" /></td>
    <td><code>string</code></td>
    <td>Voucher code</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Cloud credit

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
    <td>Credit id</td>
</tr>
<tr>
    <td><CopyableCode code="available_credit" /></td>
    <td><code>object</code></td>
    <td>Available credit</td>
</tr>
<tr>
    <td><CopyableCode code="bill" /></td>
    <td><code>string</code></td>
    <td>Credit bill id</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td>Credit description</td>
</tr>
<tr>
    <td><CopyableCode code="products" /></td>
    <td><code>array</code></td>
    <td>Use credits on following products</td>
</tr>
<tr>
    <td><CopyableCode code="total_credit" /></td>
    <td><code>object</code></td>
    <td>Total credit</td>
</tr>
<tr>
    <td><CopyableCode code="used_credit" /></td>
    <td><code>object</code></td>
    <td>Used credit</td>
</tr>
<tr>
    <td><CopyableCode code="validity" /></td>
    <td><code>object</code></td>
    <td>Credit validity</td>
</tr>
<tr>
    <td><CopyableCode code="voucher" /></td>
    <td><code>string</code></td>
    <td>Voucher code</td>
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
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get a project credit. Returns the total, used and available amounts of the credit, its validity period and the products it applies to.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List project credits. Returns the IDs of the credits added to the project.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-code"><code>code</code></a></td>
    <td></td>
    <td>Add a voucher credit. Adds the credit of a voucher code to the project.</td>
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
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>integer</code></td>
    <td>Credit id</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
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

Get a project credit. Returns the total, used and available amounts of the credit, its validity period and the products it applies to.

```sql
SELECT
id,
available_credit,
bill,
description,
products,
total_credit,
used_credit,
validity,
voucher
FROM ovh.cloud.credits
WHERE id = '{{ id }}' -- required
AND service_name = '{{ service_name }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

List project credits. Returns the IDs of the credits added to the project.

```sql
SELECT
id,
available_credit,
bill,
description,
products,
total_credit,
used_credit,
validity,
voucher
FROM ovh.cloud.credits
WHERE service_name = '{{ service_name }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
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

Add a voucher credit. Adds the credit of a voucher code to the project.

```sql
INSERT INTO ovh.cloud.credits (
code,
service_name
)
SELECT 
'{{ code }}' /* required */,
'{{ service_name }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: credits
  props:
    - name: service_name
      value: "{{ service_name }}"
      description: Required parameter for the credits resource.
    - name: code
      value: "{{ code }}"
      description: |
        Voucher code
`}</CodeBlock>

</TabItem>
</Tabs>
