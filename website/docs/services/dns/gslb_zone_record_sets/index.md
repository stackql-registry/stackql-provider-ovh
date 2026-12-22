--- 
title: gslb_zone_record_sets
hide_title: false
hide_table_of_contents: false
keywords:
  - gslb_zone_record_sets
  - dns
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gslb_zone_record_sets resource in the ovh dns service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gslb_zone_record_sets</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gslb_zone_record_sets" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.dns.gslb_zone_record_sets" /></td></tr>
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
    <td>Unique identifier of the record set</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Fully qualified domain name with a trailing dot</td>
</tr>
<tr>
    <td><CopyableCode code="health_check_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Identifier of the associated health check. Null when no health check is linked. (wire: healthCheckId)</td>
</tr>
<tr>
    <td><CopyableCode code="zone_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Identifier of the parent hosted zone (wire: zoneId)</td>
</tr>
<tr>
    <td><CopyableCode code="chain_target" /></td>
    <td><code>string</code></td>
    <td>Target record name for chained routing. Null when the record set is not chained. (wire: chainTarget)</td>
</tr>
<tr>
    <td><CopyableCode code="coordinates" /></td>
    <td><code>object</code></td>
    <td>Endpoint coordinates for GEOPROXIMITY</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Creation timestamp (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="evaluate_target_health" /></td>
    <td><code>boolean</code></td>
    <td>Whether to fall through to the global scope when a GEOLOCATION chain target is unhealthy, always false for other record sets (wire: evaluateTargetHealth)</td>
</tr>
<tr>
    <td><CopyableCode code="failover" /></td>
    <td><code>string</code></td>
    <td>Failover role of this entry, null for routing policies other than FAILOVER (PRIMARY, SECONDARY)</td>
</tr>
<tr>
    <td><CopyableCode code="geo_location" /></td>
    <td><code>object</code></td>
    <td>Geographic routing scope, required for GEOLOCATION routing. Null when not set. (wire: geoLocation)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Resource lifecycle status (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="routing_policy" /></td>
    <td><code>string</code></td>
    <td>Traffic routing policy (FAILOVER, GEOLOCATION, GEOPROXIMITY, MULTIVALUE, SIMPLE, WEIGHTED) (wire: routingPolicy)</td>
</tr>
<tr>
    <td><CopyableCode code="set_identifier" /></td>
    <td><code>string</code></td>
    <td>Identifier distinguishing entries with the same name and type, can be null only for SIMPLE routing (wire: setIdentifier)</td>
</tr>
<tr>
    <td><CopyableCode code="ttl" /></td>
    <td><code>integer</code></td>
    <td>Time to live in seconds. Record sets with the same name and type share one TTL. Updating the TTL updates all of them.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>DNS record type (A, AAAA, CNAME, MX, TXT)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last modification timestamp (wire: updatedAt)</td>
</tr>
<tr>
    <td><CopyableCode code="values" /></td>
    <td><code>array</code></td>
    <td>DNS record values. Empty when chainTarget is set.</td>
</tr>
<tr>
    <td><CopyableCode code="weight" /></td>
    <td><code>integer</code></td>
    <td>Weight from 0 to 255, required for WEIGHTED routing. Null when not set.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

GSLB record set with routing configuration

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
    <td>Unique identifier of the record set</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Fully qualified domain name with a trailing dot</td>
</tr>
<tr>
    <td><CopyableCode code="health_check_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Identifier of the associated health check. Null when no health check is linked. (wire: healthCheckId)</td>
</tr>
<tr>
    <td><CopyableCode code="zone_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Identifier of the parent hosted zone (wire: zoneId)</td>
</tr>
<tr>
    <td><CopyableCode code="chain_target" /></td>
    <td><code>string</code></td>
    <td>Target record name for chained routing. Null when the record set is not chained. (wire: chainTarget)</td>
</tr>
<tr>
    <td><CopyableCode code="coordinates" /></td>
    <td><code>object</code></td>
    <td>Endpoint coordinates for GEOPROXIMITY</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Creation timestamp (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="evaluate_target_health" /></td>
    <td><code>boolean</code></td>
    <td>Whether to fall through to the global scope when a GEOLOCATION chain target is unhealthy, always false for other record sets (wire: evaluateTargetHealth)</td>
</tr>
<tr>
    <td><CopyableCode code="failover" /></td>
    <td><code>string</code></td>
    <td>Failover role of this entry, null for routing policies other than FAILOVER (PRIMARY, SECONDARY)</td>
</tr>
<tr>
    <td><CopyableCode code="geo_location" /></td>
    <td><code>object</code></td>
    <td>Geographic routing scope, required for GEOLOCATION routing. Null when not set. (wire: geoLocation)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Resource lifecycle status (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="routing_policy" /></td>
    <td><code>string</code></td>
    <td>Traffic routing policy (FAILOVER, GEOLOCATION, GEOPROXIMITY, MULTIVALUE, SIMPLE, WEIGHTED) (wire: routingPolicy)</td>
</tr>
<tr>
    <td><CopyableCode code="set_identifier" /></td>
    <td><code>string</code></td>
    <td>Identifier distinguishing entries with the same name and type, can be null only for SIMPLE routing (wire: setIdentifier)</td>
</tr>
<tr>
    <td><CopyableCode code="ttl" /></td>
    <td><code>integer</code></td>
    <td>Time to live in seconds. Record sets with the same name and type share one TTL. Updating the TTL updates all of them.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>DNS record type (A, AAAA, CNAME, MX, TXT)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last modification timestamp (wire: updatedAt)</td>
</tr>
<tr>
    <td><CopyableCode code="values" /></td>
    <td><code>array</code></td>
    <td>DNS record values. Empty when chainTarget is set.</td>
</tr>
<tr>
    <td><CopyableCode code="weight" /></td>
    <td><code>integer</code></td>
    <td>Weight from 0 to 255, required for WEIGHTED routing. Null when not set.</td>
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
    <td><a href="#parameter-record_set_id"><code>record_set_id</code></a>, <a href="#parameter-zone_id"><code>zone_id</code></a></td>
    <td></td>
    <td>Get a GSLB record set (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-zone_id"><code>zone_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a>, <a href="#parameter-name"><code>name</code></a>, <a href="#parameter-type"><code>type</code></a></td>
    <td>List GSLB record sets in a hosted zone (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-zone_id"><code>zone_id</code></a>, <a href="#parameter-name"><code>name</code></a>, <a href="#parameter-ttl"><code>ttl</code></a>, <a href="#parameter-type"><code>type</code></a></td>
    <td></td>
    <td>Create a GSLB record set (Alpha version)</td>
</tr>
<tr>
    <td><a href="#update"><CopyableCode code="update" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-record_set_id"><code>record_set_id</code></a>, <a href="#parameter-zone_id"><code>zone_id</code></a></td>
    <td></td>
    <td>Omitted fields keep their current value. A null value removes a field, except `ttl` and `values`, which cannot be null.&lt;br /&gt;&lt;br /&gt;Record sets with the same name and type share one TTL. Updating the TTL updates all of them.&lt;br /&gt;&lt;br /&gt;Linking a health check also requires the `gslbHealthCheck:apiovh:get` action on that health check. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-record_set_id"><code>record_set_id</code></a>, <a href="#parameter-zone_id"><code>zone_id</code></a></td>
    <td></td>
    <td>Delete a GSLB record set (Alpha version)</td>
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
<tr id="parameter-record_set_id">
    <td><CopyableCode code="record_set_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Record set ID (wire: recordSetId)</td>
</tr>
<tr id="parameter-zone_id">
    <td><CopyableCode code="zone_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Zone ID (wire: zoneId)</td>
</tr>
<tr id="parameter-name">
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Filter by exact record set name, ignoring case. The trailing dot is optional.</td>
</tr>
<tr id="parameter-type">
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Filter by DNS record type</td>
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

Get a GSLB record set (Alpha version)

```sql
SELECT
id,
name,
health_check_id,
zone_id,
chain_target,
coordinates,
created_at,
evaluate_target_health,
failover,
geo_location,
resource_status,
routing_policy,
set_identifier,
ttl,
type,
updated_at,
values,
weight
FROM ovh.dns.gslb_zone_record_sets
WHERE record_set_id = '{{ record_set_id }}' -- required
AND zone_id = '{{ zone_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

List GSLB record sets in a hosted zone (Alpha version)

```sql
SELECT
id,
name,
health_check_id,
zone_id,
chain_target,
coordinates,
created_at,
evaluate_target_health,
failover,
geo_location,
resource_status,
routing_policy,
set_identifier,
ttl,
type,
updated_at,
values,
weight
FROM ovh.dns.gslb_zone_record_sets
WHERE zone_id = '{{ zone_id }}' -- required
AND x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
AND name = '{{ name }}'
AND type = '{{ type }}'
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

Create a GSLB record set (Alpha version)

```sql
INSERT INTO ovh.dns.gslb_zone_record_sets (
chain_target,
coordinates,
evaluate_target_health,
failover,
geo_location,
health_check_id,
name,
routing_policy,
set_identifier,
ttl,
type,
values,
weight,
zone_id
)
SELECT 
'{{ chain_target }}',
'{{ coordinates }}',
{{ evaluate_target_health }},
'{{ failover }}',
'{{ geo_location }}',
'{{ health_check_id }}',
'{{ name }}' /* required */,
'{{ routing_policy }}',
'{{ set_identifier }}',
{{ ttl }} /* required */,
'{{ type }}' /* required */,
'{{ values }}',
{{ weight }},
'{{ zone_id }}'
RETURNING
id,
name,
health_check_id,
zone_id,
chain_target,
coordinates,
created_at,
evaluate_target_health,
failover,
geo_location,
resource_status,
routing_policy,
set_identifier,
ttl,
type,
updated_at,
values,
weight
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: gslb_zone_record_sets
  props:
    - name: zone_id
      value: "{{ zone_id }}"
      description: Required parameter for the gslb_zone_record_sets resource.
    - name: chain_target
      value: "{{ chain_target }}"
      description: |
        Target record name for chaining, up to three hops. Unavailable for GEOPROXIMITY parents.
    - name: coordinates
      description: |
        Endpoint coordinates, required for GEOPROXIMITY routing
      value:
        latitude: {{ latitude }}
        longitude: {{ longitude }}
    - name: evaluate_target_health
      value: {{ evaluate_target_health }}
      description: |
        Whether to fall through to the global scope when the chain target is unhealthy. Only supported for GEOLOCATION chains.
    - name: failover
      value: "{{ failover }}"
      description: |
        Failover role of this entry, required for FAILOVER routing. PRIMARY requires a health check. Immutable after creation.
      valid_values: ['PRIMARY', 'SECONDARY']
    - name: geo_location
      description: |
        Geographic scope of this entry, required for GEOLOCATION routing. An empty object is the global fallback.
      value:
        continentCode: "{{ continentCode }}"
        countryCode: "{{ countryCode }}"
        subdivisionCode: "{{ subdivisionCode }}"
    - name: health_check_id
      value: "{{ health_check_id }}"
      description: |
        Associated health check. Unsupported for SIMPLE.
    - name: name
      value: "{{ name }}"
      description: |
        Fully qualified domain name in the hosted zone, ending with a dot. Immutable after creation.
    - name: routing_policy
      value: "{{ routing_policy }}"
      description: |
        Traffic routing policy, defaults to SIMPLE. Immutable after creation.
      valid_values: ['FAILOVER', 'GEOLOCATION', 'GEOPROXIMITY', 'MULTIVALUE', 'SIMPLE', 'WEIGHTED']
    - name: set_identifier
      value: "{{ set_identifier }}"
      description: |
        Identifier that distinguishes entries with the same name and type. Required for non-SIMPLE routing. At most 128 characters.
    - name: ttl
      value: {{ ttl }}
      description: |
        Time to live in seconds. Record sets with the same name and type share one TTL. The value must equal the TTL of any existing one. From 0 to 2147483647.
    - name: type
      value: "{{ type }}"
      description: |
        DNS record type. FAILOVER, GEOLOCATION, MULTIVALUE and GEOPROXIMITY require A or AAAA. Immutable after creation.
      valid_values: ['A', 'AAAA', 'CNAME', 'MX', 'TXT']
    - name: values
      value:
        - "{{ values }}"
      description: |
        Record values. Required unless \`chainTarget\` is set. A \`CNAME\` accepts a single value. \`MULTIVALUE\` and \`GEOPROXIMITY\` accept one value per entry.
    - name: weight
      value: {{ weight }}
      description: |
        Relative weight of this entry for WEIGHTED routing. Required for WEIGHTED routing. From 0 to 255.
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update"
    values={[
        { label: 'update', value: 'update' }
    ]}
>
<TabItem value="update">

Omitted fields keep their current value. A null value removes a field, except `ttl` and `values`, which cannot be null.&lt;br /&gt;&lt;br /&gt;Record sets with the same name and type share one TTL. Updating the TTL updates all of them.&lt;br /&gt;&lt;br /&gt;Linking a health check also requires the `gslbHealthCheck:apiovh:get` action on that health check. (Alpha version)

```sql
UPDATE ovh.dns.gslb_zone_record_sets
SET 
chain_target = '{{ chain_target }}',
coordinates = '{{ coordinates }}',
evaluate_target_health = {{ evaluate_target_health }},
geo_location = '{{ geo_location }}',
health_check_id = '{{ health_check_id }}',
set_identifier = '{{ set_identifier }}',
ttl = {{ ttl }},
values = '{{ values }}',
weight = {{ weight }}
WHERE 
record_set_id = '{{ record_set_id }}' --required
AND zone_id = '{{ zone_id }}' --required
RETURNING
id,
name,
health_check_id,
zone_id,
chain_target,
coordinates,
created_at,
evaluate_target_health,
failover,
geo_location,
resource_status,
routing_policy,
set_identifier,
ttl,
type,
updated_at,
values,
weight;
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

Delete a GSLB record set (Alpha version)

```sql
DELETE FROM ovh.dns.gslb_zone_record_sets
WHERE record_set_id = '{{ record_set_id }}' --required
AND zone_id = '{{ zone_id }}' --required
;
```
</TabItem>
</Tabs>
