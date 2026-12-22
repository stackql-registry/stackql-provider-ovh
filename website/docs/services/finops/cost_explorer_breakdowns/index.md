--- 
title: cost_explorer_breakdowns
hide_title: false
hide_table_of_contents: false
keywords:
  - cost_explorer_breakdowns
  - finops
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the cost_explorer_breakdowns resource in the ovh finops service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>cost_explorer_breakdowns</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="cost_explorer_breakdowns" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.finops.cost_explorer_breakdowns" /></td></tr>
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
    <td><CopyableCode code="id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Unique identifier of the computation</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date when the computation was started (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="errors" /></td>
    <td><code>array</code></td>
    <td>Errors that ended the computation. Empty unless the status is ERROR.</td>
</tr>
<tr>
    <td><CopyableCode code="result" /></td>
    <td><code>object</code></td>
    <td>Cost breakdown. Null unless the status is DONE.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Status of the computation: PENDING, RUNNING, DONE or ERROR. DONE and ERROR are final. (DONE, ERROR, PENDING, RUNNING, SCHEDULED, WAITING_USER_INPUT)</td>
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
    <td><a href="#parameter-breakdown_id"><code>breakdown_id</code></a></td>
    <td></td>
    <td>Returns the status of a computation started with POST /v2/finops/costExplorer/breakdown. Poll this route until the status is DONE or ERROR. The result is set when the status is DONE.&lt;br /&gt;&lt;br /&gt;Returns 404 when:&lt;br /&gt;&lt;br /&gt;- the account has no computation with this identifier;&lt;br /&gt;- the computation has expired. (Beta version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-from"><code>from</code></a>, <a href="#parameter-granularity"><code>granularity</code></a>, <a href="#parameter-to"><code>to</code></a></td>
    <td></td>
    <td>Starts the asynchronous computation of the cost of the account over a range, split into periods of the granularity and into series of the groupBy dimension.&lt;br /&gt;&lt;br /&gt;The amount of a period is the cost recognized during that period: the cost that first appears in the billing data during the period, not the cost of the usage of the period.&lt;br /&gt;&lt;br /&gt;The granularity is the finest one used: when the range holds more than 744 periods of this width, the computation uses a coarser one, and the result gives the one used.&lt;br /&gt;&lt;br /&gt;Read the progress and the result with GET /v2/finops/costExplorer/breakdown/&#123;breakdownId&#125;.&lt;br /&gt;&lt;br /&gt;Returns 400 when:&lt;br /&gt;&lt;br /&gt;- from is not before to;&lt;br /&gt;- two filters name the same dimension;&lt;br /&gt;- groupBy or a filter names a dimension that GET /v2/finops/costExplorer/dimension does not list.&lt;br /&gt;&lt;br /&gt;Returns 400 with the class `Client::BadRequest::FeatureUnavailable` when the account is not enrolled in the Cost Explorer.&lt;br /&gt;&lt;br /&gt;Returns 400 with the class `Client::BadRequest::DataUnavailable` when the Cost Explorer has no data of the account before the end of the range.&lt;br /&gt;&lt;br /&gt;Returns 429 when the account already has too many breakdowns and dimension value listings in progress. Start again when one of them ends. (Beta version)</td>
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
<tr id="parameter-breakdown_id">
    <td><CopyableCode code="breakdown_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Breakdown ID (wire: breakdownId)</td>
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

Returns the status of a computation started with POST /v2/finops/costExplorer/breakdown. Poll this route until the status is DONE or ERROR. The result is set when the status is DONE.&lt;br /&gt;&lt;br /&gt;Returns 404 when:&lt;br /&gt;&lt;br /&gt;- the account has no computation with this identifier;&lt;br /&gt;- the computation has expired. (Beta version)

```sql
SELECT
id,
created_at,
errors,
result,
status
FROM ovh.finops.cost_explorer_breakdowns
WHERE breakdown_id = '{{ breakdown_id }}' -- required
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

Starts the asynchronous computation of the cost of the account over a range, split into periods of the granularity and into series of the groupBy dimension.&lt;br /&gt;&lt;br /&gt;The amount of a period is the cost recognized during that period: the cost that first appears in the billing data during the period, not the cost of the usage of the period.&lt;br /&gt;&lt;br /&gt;The granularity is the finest one used: when the range holds more than 744 periods of this width, the computation uses a coarser one, and the result gives the one used.&lt;br /&gt;&lt;br /&gt;Read the progress and the result with GET /v2/finops/costExplorer/breakdown/&#123;breakdownId&#125;.&lt;br /&gt;&lt;br /&gt;Returns 400 when:&lt;br /&gt;&lt;br /&gt;- from is not before to;&lt;br /&gt;- two filters name the same dimension;&lt;br /&gt;- groupBy or a filter names a dimension that GET /v2/finops/costExplorer/dimension does not list.&lt;br /&gt;&lt;br /&gt;Returns 400 with the class `Client::BadRequest::FeatureUnavailable` when the account is not enrolled in the Cost Explorer.&lt;br /&gt;&lt;br /&gt;Returns 400 with the class `Client::BadRequest::DataUnavailable` when the Cost Explorer has no data of the account before the end of the range.&lt;br /&gt;&lt;br /&gt;Returns 429 when the account already has too many breakdowns and dimension value listings in progress. Start again when one of them ends. (Beta version)

```sql
INSERT INTO ovh.finops.cost_explorer_breakdowns (
currency,
filters,
from,
granularity,
group_by,
to
)
SELECT 
'{{ currency }}',
'{{ filters }}',
'{{ from }}' /* required */,
'{{ granularity }}' /* required */,
'{{ group_by }}',
'{{ to }}' /* required */
RETURNING
id,
created_at,
errors,
result,
status
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: cost_explorer_breakdowns
  props:
    - name: currency
      value: "{{ currency }}"
      description: |
        Currency to keep, for example EUR: only the cost lines billed in this currency are kept. Needed only when the cost lines of the range hold a non-zero cost in more than one currency. Null keeps every currency. The computation then ends in ERROR when more than one currency is present, and the error message lists them.
      valid_values: ['AUD', 'CAD', 'CZK', 'EUR', 'GBP', 'INR', 'LTL', 'MAD', 'PLN', 'POINTS', 'SGD', 'TND', 'USD', 'XOF']
    - name: filters
      description: |
        Filters on the cost lines. A cost line is kept when it passes every filter, and a dimension without a filter keeps every value. Null or empty keeps every cost line.
      value:
        - dimension: "{{ dimension }}"
          values: "{{ values }}"
    - name: from
      value: "{{ from }}"
      description: |
        Start of the range, included
    - name: granularity
      value: "{{ granularity }}"
      description: |
        Finest width of a period. The computation uses a coarser one when the range holds more than 744 periods of this width.
      valid_values: ['DAY', 'HOUR', 'MONTH']
    - name: group_by
      value: "{{ group_by }}"
      description: |
        Key of the dimension whose values split the cost into series, as GET /v2/finops/costExplorer/dimension lists it. Null groups by CATEGORY.
    - name: to
      value: "{{ to }}"
      description: |
        End of the range, excluded. It must be after from.
`}</CodeBlock>

</TabItem>
</Tabs>
