--- 
title: resources
hide_title: false
hide_table_of_contents: false
keywords:
  - resources
  - cloud_hsm
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the resources resource in the ovh cloud_hsm service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>resources</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="resources" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.cloud_hsm.resources" /></td></tr>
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
    <td><code>string (uuid)</code></td>
    <td>Unique identifier of the Cloud HSM service</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of `targetSpec`. Send it back in the body of a PUT request to detect concurrent updates.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the Cloud HSM service was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the Cloud HSM service: its region, its partitions and its IP allowlist (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="iam" /></td>
    <td><code>object</code></td>
    <td>IAM resource metadata</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness of the Cloud HSM service. Partitions can be used only in `READY` status. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Target specification of the Cloud HSM service, which holds its IP allowlist (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last update of the Cloud HSM service. Null when it was never updated since its creation. (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A Cloud HSM service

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
    <td>Unique identifier of the Cloud HSM service</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of `targetSpec`. Send it back in the body of a PUT request to detect concurrent updates.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the Cloud HSM service was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the Cloud HSM service: its region, its partitions and its IP allowlist (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="iam" /></td>
    <td><code>object</code></td>
    <td>IAM resource metadata</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness of the Cloud HSM service. Partitions can be used only in `READY` status. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Target specification of the Cloud HSM service, which holds its IP allowlist (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last update of the Cloud HSM service. Null when it was never updated since its creation. (wire: updatedAt)</td>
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
    <td><a href="#parameter-cloud_hsm_id"><code>cloud_hsm_id</code></a></td>
    <td></td>
    <td>Returns the Cloud HSM service, its region and its partitions, one per HSM appliance. (Beta version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a>, <a href="#parameter-iam_tags"><code>iam_tags</code></a></td>
    <td>Returns the Cloud HSM services, each with its region and its partitions. (Beta version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-cloud_hsm_id"><code>cloud_hsm_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Replaces the target specification of the Cloud HSM service. Its only setting is the IP allowlist. This list holds the source IP ranges allowed to send KMIP (Key Management Interoperability Protocol) requests to the service.&lt;br /&gt;&lt;br /&gt;The request is a full replacement. The `ipAllowlist` sent replaces the one currently set. To add a range, send the current list plus the new range. An empty list allows any IP.&lt;br /&gt;&lt;br /&gt;The `checksum` protects your change against concurrent updates. To use it:&lt;br /&gt;1. Get the service. Keep its `checksum` and its `targetSpec`.&lt;br /&gt;2. Send the new `targetSpec` with that `checksum`.&lt;br /&gt;3. When the service changed since your read, the request is refused with a 412 (`ChecksumMismatch`). Get the service again and redo your change.&lt;br /&gt;&lt;br /&gt;When the `checksum` is omitted, the update is applied without this check, and it can overwrite a concurrent change.&lt;br /&gt;&lt;br /&gt;The update is done when the response is sent. The response carries the new `targetSpec` and its new `checksum`. The ranges are returned as stored, in normalized form and sorted by address.&lt;br /&gt;&lt;br /&gt;A new IP allowlist is enforced within 30 seconds, on new connections and on the connections already open.&lt;br /&gt;&lt;br /&gt;The service must be in `READY` status. (Beta version)</td>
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
<tr id="parameter-cloud_hsm_id">
    <td><CopyableCode code="cloud_hsm_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Cloud hsmid (wire: cloudHSMId)</td>
</tr>
<tr id="parameter-iam_tags">
    <td><CopyableCode code="iam_tags" /></td>
    <td><code>object</code></td>
    <td>Filter resources on IAM tags (wire: iamTags)</td>
</tr>
<tr id="parameter-x_pagination_cursor">
    <td><CopyableCode code="x_pagination_cursor" /></td>
    <td><code>string</code></td>
    <td>Pagination cursor (wire: X-Pagination-Cursor)</td>
</tr>
<tr id="parameter-x_pagination_size">
    <td><CopyableCode code="x_pagination_size" /></td>
    <td><code>integer</code></td>
    <td>Pagination size (wire: X-Pagination-Size)</td>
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

Returns the Cloud HSM service, its region and its partitions, one per HSM appliance. (Beta version)

```sql
SELECT
id,
checksum,
created_at,
current_state,
iam,
resource_status,
target_spec,
updated_at
FROM ovh.cloud_hsm.resources
WHERE cloud_hsm_id = '{{ cloud_hsm_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

Returns the Cloud HSM services, each with its region and its partitions. (Beta version)

```sql
SELECT
id,
checksum,
created_at,
current_state,
iam,
resource_status,
target_spec,
updated_at
FROM ovh.cloud_hsm.resources
WHERE x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
AND iam_tags = '{{ iam_tags }}'
;
```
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

Replaces the target specification of the Cloud HSM service. Its only setting is the IP allowlist. This list holds the source IP ranges allowed to send KMIP (Key Management Interoperability Protocol) requests to the service.&lt;br /&gt;&lt;br /&gt;The request is a full replacement. The `ipAllowlist` sent replaces the one currently set. To add a range, send the current list plus the new range. An empty list allows any IP.&lt;br /&gt;&lt;br /&gt;The `checksum` protects your change against concurrent updates. To use it:&lt;br /&gt;1. Get the service. Keep its `checksum` and its `targetSpec`.&lt;br /&gt;2. Send the new `targetSpec` with that `checksum`.&lt;br /&gt;3. When the service changed since your read, the request is refused with a 412 (`ChecksumMismatch`). Get the service again and redo your change.&lt;br /&gt;&lt;br /&gt;When the `checksum` is omitted, the update is applied without this check, and it can overwrite a concurrent change.&lt;br /&gt;&lt;br /&gt;The update is done when the response is sent. The response carries the new `targetSpec` and its new `checksum`. The ranges are returned as stored, in normalized form and sorted by address.&lt;br /&gt;&lt;br /&gt;A new IP allowlist is enforced within 30 seconds, on new connections and on the connections already open.&lt;br /&gt;&lt;br /&gt;The service must be in `READY` status. (Beta version)

```sql
REPLACE ovh.cloud_hsm.resources
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
cloud_hsm_id = '{{ cloud_hsm_id }}' --required
AND target_spec = '{{ target_spec }}' --required
RETURNING
id,
checksum,
created_at,
current_state,
resource_status,
target_spec,
updated_at;
```
</TabItem>
</Tabs>
