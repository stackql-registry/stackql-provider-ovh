--- 
title: tasks
hide_title: false
hide_table_of_contents: false
keywords:
  - tasks
  - nutanix
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the tasks resource in the ovh nutanix service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>tasks</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="tasks" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.nutanix.tasks" /></td></tr>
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
    <td><CopyableCode code="task_id" /></td>
    <td><code>integer</code></td>
    <td>Unique identifier of the task (wire: taskId)</td>
</tr>
<tr>
    <td><CopyableCode code="current_step" /></td>
    <td><code>integer</code></td>
    <td>Position of the current step, from 1 to totalSteps. 0 when the step is unknown. (wire: currentStep)</td>
</tr>
<tr>
    <td><CopyableCode code="done_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Completion date of the task. Null until the task is done. (wire: doneDate)</td>
</tr>
<tr>
    <td><CopyableCode code="function" /></td>
    <td><code>string</code></td>
    <td>Function of the task: what the task does on the cluster (nutanixDeployment)</td>
</tr>
<tr>
    <td><CopyableCode code="last_update" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last update of the task (wire: lastUpdate)</td>
</tr>
<tr>
    <td><CopyableCode code="nodes_progress" /></td>
    <td><code>array</code></td>
    <td>Installation stage of each node of the cluster, the orchestrator first. Null outside the clusterDeployment phase. (wire: nodesProgress)</td>
</tr>
<tr>
    <td><CopyableCode code="phase" /></td>
    <td><code>string</code></td>
    <td>Phase of the current step. finalization once the task is done, other for a step not attached to a phase yet (clusterDeployment, configuration, finalization, networkSetup, other, vrackSetup)</td>
</tr>
<tr>
    <td><CopyableCode code="start_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Start date of the task. Null when unknown. (wire: startDate)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Status of the task (cancelled, customerError, doing, done, init, ovhError, todo)</td>
</tr>
<tr>
    <td><CopyableCode code="total_steps" /></td>
    <td><code>integer</code></td>
    <td>Number of steps of the task (wire: totalSteps)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Task of a Nutanix cluster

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
    <td><CopyableCode code="task_id" /></td>
    <td><code>integer</code></td>
    <td>Unique identifier of the task (wire: taskId)</td>
</tr>
<tr>
    <td><CopyableCode code="current_step" /></td>
    <td><code>integer</code></td>
    <td>Position of the current step, from 1 to totalSteps. 0 when the step is unknown. (wire: currentStep)</td>
</tr>
<tr>
    <td><CopyableCode code="done_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Completion date of the task. Null until the task is done. (wire: doneDate)</td>
</tr>
<tr>
    <td><CopyableCode code="function" /></td>
    <td><code>string</code></td>
    <td>Function of the task: what the task does on the cluster (nutanixDeployment)</td>
</tr>
<tr>
    <td><CopyableCode code="last_update" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last update of the task (wire: lastUpdate)</td>
</tr>
<tr>
    <td><CopyableCode code="nodes_progress" /></td>
    <td><code>array</code></td>
    <td>Installation stage of each node of the cluster, the orchestrator first. Null outside the clusterDeployment phase. (wire: nodesProgress)</td>
</tr>
<tr>
    <td><CopyableCode code="phase" /></td>
    <td><code>string</code></td>
    <td>Phase of the current step. finalization once the task is done, other for a step not attached to a phase yet (clusterDeployment, configuration, finalization, networkSetup, other, vrackSetup)</td>
</tr>
<tr>
    <td><CopyableCode code="start_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Start date of the task. Null when unknown. (wire: startDate)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Status of the task (cancelled, customerError, doing, done, init, ovhError, todo)</td>
</tr>
<tr>
    <td><CopyableCode code="total_steps" /></td>
    <td><code>integer</code></td>
    <td>Number of steps of the task (wire: totalSteps)</td>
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
    <td><a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-task_id"><code>task_id</code></a></td>
    <td></td>
    <td>Returns a task of the cluster with its status, its dates and its progress: current step, number of steps and phase. During the deployment of the cluster, it also returns the installation stage of each node. (Beta version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-status"><code>status</code></a>, <a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>Returns the identifiers of the tasks of the cluster that are not archived, most recent first: installation, redeployment, scale-out and scale-in. Can be filtered by status. (Beta version)</td>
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
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>Service name (wire: serviceName)</td>
</tr>
<tr id="parameter-task_id">
    <td><CopyableCode code="task_id" /></td>
    <td><code>integer</code></td>
    <td>Task ID (wire: taskId)</td>
</tr>
<tr id="parameter-status">
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Filter the tasks by status</td>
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

Returns a task of the cluster with its status, its dates and its progress: current step, number of steps and phase. During the deployment of the cluster, it also returns the installation stage of each node. (Beta version)

```sql
SELECT
task_id,
current_step,
done_date,
function,
last_update,
nodes_progress,
phase,
start_date,
status,
total_steps
FROM ovh.nutanix.tasks
WHERE service_name = '{{ service_name }}' -- required
AND task_id = '{{ task_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

Returns the identifiers of the tasks of the cluster that are not archived, most recent first: installation, redeployment, scale-out and scale-in. Can be filtered by status. (Beta version)

```sql
SELECT
task_id,
current_step,
done_date,
function,
last_update,
nodes_progress,
phase,
start_date,
status,
total_steps
FROM ovh.nutanix.tasks
WHERE service_name = '{{ service_name }}' -- required
AND status = '{{ status }}'
AND x_pagination_mode = '{{ x_pagination_mode }}'
;
```
</TabItem>
</Tabs>
