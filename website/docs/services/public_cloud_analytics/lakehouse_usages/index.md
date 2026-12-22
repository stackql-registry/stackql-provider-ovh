--- 
title: lakehouse_usages
hide_title: false
hide_table_of_contents: false
keywords:
  - lakehouse_usages
  - public_cloud_analytics
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lakehouse_usages resource in the ovh public_cloud_analytics service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>lakehouse_usages</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="lakehouse_usages" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_analytics.lakehouse_usages" /></td></tr>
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
    <td><CopyableCode code="activity" /></td>
    <td><code>object</code></td>
    <td>Counters of every engine of the lakehouse</td>
</tr>
<tr>
    <td><CopyableCode code="catalogs" /></td>
    <td><code>array</code></td>
    <td>One entry per catalog read during the window, the most data scanned first, then one entry with a null catalogId summing the catalogs deleted since, when they were read</td>
</tr>
<tr>
    <td><CopyableCode code="compute" /></td>
    <td><code>array</code></td>
    <td>The shared SQL endpoint first, then one entry per DEDICATED Compute Pool that ran queries, then one entry with a null computePoolId summing the DEDICATED Compute Pools deleted since, when they ran queries</td>
</tr>
<tr>
    <td><CopyableCode code="counters_since" /></td>
    <td><code>string (date-time)</code></td>
    <td>Start of the first UTC day from which failedQueries, elapsedTotalMilliseconds and the statements-only latency are counted. A period starting before it has them null and its latency covers every query. (wire: countersSince)</td>
</tr>
<tr>
    <td><CopyableCode code="data_since" /></td>
    <td><code>string (date-time)</code></td>
    <td>Start of the first UTC day the region counted a query of the lakehouse. Null when it has counted none. (wire: dataSince)</td>
</tr>
<tr>
    <td><CopyableCode code="dedicated_compute_measured" /></td>
    <td><code>boolean</code></td>
    <td>Whether the region counts the queries of DEDICATED Compute Pools. While false, compute lists the shared SQL endpoint only. (wire: dedicatedComputeMeasured)</td>
</tr>
<tr>
    <td><CopyableCode code="generated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the counters were read: the end of the window (wire: generatedAt)</td>
</tr>
<tr>
    <td><CopyableCode code="previous_window_start" /></td>
    <td><code>string (date-time)</code></td>
    <td>Start of the previous window, seven days before windowStart (wire: previousWindowStart)</td>
</tr>
<tr>
    <td><CopyableCode code="window_start" /></td>
    <td><code>string (date-time)</code></td>
    <td>Start of the window: 00:00 UTC six days before today (wire: windowStart)</td>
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
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Returns the queries your lakehouse ran over the last seven UTC days, today included, and the seven days before: counts, failures, data scanned, CPU time and latency, in total, per day, per catalog and per engine. The figures are read live from the region at each call and are indicative: they are not what you are billed. They carry no statement, user or table name. The data console of the lakehouse shows those.&lt;br /&gt;&lt;br /&gt;Latency figures are upper bounds of buckets of elapsed time, which includes queueing. Counters the region started to record on countersSince are null for a period that starts before it. A lakehouse with no query activity yet answers zeros, over seven days and five bands. Only while the region does not hold the lakehouse yet, or does not serve its activity yet, are daily and latencyBands empty. (Alpha version)</td>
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
<tr id="parameter-lakehouse_id">
    <td><CopyableCode code="lakehouse_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Lakehouse ID (wire: lakehouseId)</td>
</tr>
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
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

Returns the queries your lakehouse ran over the last seven UTC days, today included, and the seven days before: counts, failures, data scanned, CPU time and latency, in total, per day, per catalog and per engine. The figures are read live from the region at each call and are indicative: they are not what you are billed. They carry no statement, user or table name. The data console of the lakehouse shows those.&lt;br /&gt;&lt;br /&gt;Latency figures are upper bounds of buckets of elapsed time, which includes queueing. Counters the region started to record on countersSince are null for a period that starts before it. A lakehouse with no query activity yet answers zeros, over seven days and five bands. Only while the region does not hold the lakehouse yet, or does not serve its activity yet, are daily and latencyBands empty. (Alpha version)

```sql
SELECT
activity,
catalogs,
compute,
counters_since,
data_since,
dedicated_compute_measured,
generated_at,
previous_window_start,
window_start
FROM ovh.public_cloud_analytics.lakehouse_usages
WHERE lakehouse_id = '{{ lakehouse_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
