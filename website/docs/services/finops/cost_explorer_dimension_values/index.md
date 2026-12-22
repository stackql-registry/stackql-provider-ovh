--- 
title: cost_explorer_dimension_values
hide_title: false
hide_table_of_contents: false
keywords:
  - cost_explorer_dimension_values
  - finops
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the cost_explorer_dimension_values resource in the ovh finops service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>cost_explorer_dimension_values</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="cost_explorer_dimension_values" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.finops.cost_explorer_dimension_values" /></td></tr>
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
    <td>Unique identifier of the listing</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date when the listing was started (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="errors" /></td>
    <td><code>array</code></td>
    <td>Errors that ended the listing. Empty unless the status is ERROR.</td>
</tr>
<tr>
    <td><CopyableCode code="result" /></td>
    <td><code>array</code></td>
    <td>Values of each dimension, in the order of GET /v2/finops/costExplorer/dimension. Null unless the status is DONE.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Status of the listing: PENDING, RUNNING, DONE or ERROR. DONE and ERROR are final. (DONE, ERROR, PENDING, RUNNING, SCHEDULED, WAITING_USER_INPUT)</td>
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
    <td><a href="#parameter-dimension_value_id"><code>dimension_value_id</code></a></td>
    <td></td>
    <td>Returns the status of a listing started with POST /v2/finops/costExplorer/dimensionValue. Poll this route until the status is DONE or ERROR. The result is set when the status is DONE.&lt;br /&gt;&lt;br /&gt;Returns 404 when:&lt;br /&gt;&lt;br /&gt;- the account has no listing with this identifier;&lt;br /&gt;- the listing has expired. (Beta version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-from"><code>from</code></a>, <a href="#parameter-to"><code>to</code></a></td>
    <td></td>
    <td>Starts the asynchronous listing of the distinct values of every dimension that appear in the cost lines of the range. Each value can feed the matching filter of POST /v2/finops/costExplorer/breakdown.&lt;br /&gt;&lt;br /&gt;Read the progress and the result with GET /v2/finops/costExplorer/dimensionValue/&#123;dimensionValueId&#125;.&lt;br /&gt;&lt;br /&gt;Returns 400 when from is not before to.&lt;br /&gt;&lt;br /&gt;Returns 400 with the class `Client::BadRequest::FeatureUnavailable` when the account is not enrolled in the Cost Explorer.&lt;br /&gt;&lt;br /&gt;Returns 400 with the class `Client::BadRequest::DataUnavailable` when the Cost Explorer has no data of the account before the end of the range.&lt;br /&gt;&lt;br /&gt;Returns 429 when the account already has too many breakdowns and dimension value listings in progress. Start again when one of them ends. (Beta version)</td>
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
<tr id="parameter-dimension_value_id">
    <td><CopyableCode code="dimension_value_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Dimension value ID (wire: dimensionValueId)</td>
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

Returns the status of a listing started with POST /v2/finops/costExplorer/dimensionValue. Poll this route until the status is DONE or ERROR. The result is set when the status is DONE.&lt;br /&gt;&lt;br /&gt;Returns 404 when:&lt;br /&gt;&lt;br /&gt;- the account has no listing with this identifier;&lt;br /&gt;- the listing has expired. (Beta version)

```sql
SELECT
id,
created_at,
errors,
result,
status
FROM ovh.finops.cost_explorer_dimension_values
WHERE dimension_value_id = '{{ dimension_value_id }}' -- required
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

Starts the asynchronous listing of the distinct values of every dimension that appear in the cost lines of the range. Each value can feed the matching filter of POST /v2/finops/costExplorer/breakdown.&lt;br /&gt;&lt;br /&gt;Read the progress and the result with GET /v2/finops/costExplorer/dimensionValue/&#123;dimensionValueId&#125;.&lt;br /&gt;&lt;br /&gt;Returns 400 when from is not before to.&lt;br /&gt;&lt;br /&gt;Returns 400 with the class `Client::BadRequest::FeatureUnavailable` when the account is not enrolled in the Cost Explorer.&lt;br /&gt;&lt;br /&gt;Returns 400 with the class `Client::BadRequest::DataUnavailable` when the Cost Explorer has no data of the account before the end of the range.&lt;br /&gt;&lt;br /&gt;Returns 429 when the account already has too many breakdowns and dimension value listings in progress. Start again when one of them ends. (Beta version)

```sql
INSERT INTO ovh.finops.cost_explorer_dimension_values (
from,
to
)
SELECT 
'{{ from }}' /* required */,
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
- name: cost_explorer_dimension_values
  props:
    - name: from
      value: "{{ from }}"
      description: |
        Start of the range, included
    - name: to
      value: "{{ to }}"
      description: |
        End of the range, excluded. It must be after from.
`}</CodeBlock>

</TabItem>
</Tabs>
