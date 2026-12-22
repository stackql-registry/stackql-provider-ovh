--- 
title: gslb_health_checks
hide_title: false
hide_table_of_contents: false
keywords:
  - gslb_health_checks
  - dns
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gslb_health_checks resource in the ovh dns service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gslb_health_checks</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gslb_health_checks" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.dns.gslb_health_checks" /></td></tr>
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
    <td>Unique identifier of the health check</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Optional health check name</td>
</tr>
<tr>
    <td><CopyableCode code="dns_query_name" /></td>
    <td><code>string</code></td>
    <td>Name queried by DNS health checks, required for the DNS type. Null when not set. (wire: dnsQueryName)</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Creation timestamp (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="disabled" /></td>
    <td><code>boolean</code></td>
    <td>Whether check execution is disabled</td>
</tr>
<tr>
    <td><CopyableCode code="dns_record_type" /></td>
    <td><code>string</code></td>
    <td>Record type queried by DNS health checks, required for the DNS type. Null when not set. (A, AAAA, CNAME, MX, TXT) (wire: dnsRecordType)</td>
</tr>
<tr>
    <td><CopyableCode code="failure_threshold" /></td>
    <td><code>integer</code></td>
    <td>Consecutive failures before marking the endpoint unhealthy (wire: failureThreshold)</td>
</tr>
<tr>
    <td><CopyableCode code="fqdn" /></td>
    <td><code>string</code></td>
    <td>FQDN used for the HTTP Host header and TLS SNI. Null when the check targets only ipAddress.</td>
</tr>
<tr>
    <td><CopyableCode code="health_status" /></td>
    <td><code>string</code></td>
    <td>Current endpoint health (HEALTHY, UNHEALTHY, UNKNOWN) (wire: healthStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="iam" /></td>
    <td><code>object</code></td>
    <td>IAM resource metadata</td>
</tr>
<tr>
    <td><CopyableCode code="inverted" /></td>
    <td><code>boolean</code></td>
    <td>Whether health status is inverted</td>
</tr>
<tr>
    <td><CopyableCode code="ip_address" /></td>
    <td><code>string (ipv4)</code></td>
    <td>Public IPv4 or IPv6 endpoint address. Null when the check targets only fqdn. (example: 192.0.2.0) (wire: ipAddress)</td>
</tr>
<tr>
    <td><CopyableCode code="last_checked_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last execution timestamp. Null until the first check has run. (wire: lastCheckedAt)</td>
</tr>
<tr>
    <td><CopyableCode code="last_error" /></td>
    <td><code>string</code></td>
    <td>Error of the most recent check. Null when that check succeeded or no check has run yet. (wire: lastError)</td>
</tr>
<tr>
    <td><CopyableCode code="port" /></td>
    <td><code>integer</code></td>
    <td>Endpoint port, null for protocols that do not use one, such as ICMP</td>
</tr>
<tr>
    <td><CopyableCode code="request_interval" /></td>
    <td><code>integer</code></td>
    <td>Interval between checks, 10 or 30 seconds (wire: requestInterval)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_path" /></td>
    <td><code>string</code></td>
    <td>HTTP request path, required for the HTTP, HTTPS, HTTP_STR_MATCH and HTTPS_STR_MATCH types. Null when not set. (wire: resourcePath)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Resource lifecycle status (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="search_string" /></td>
    <td><code>string</code></td>
    <td>String expected in the HTTP response body, required for the HTTP_STR_MATCH and HTTPS_STR_MATCH types. Null when not set. (wire: searchString)</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Health check protocol (DNS, HTTP, HTTPS, HTTPS_STR_MATCH, HTTP_STR_MATCH, ICMP, TCP)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last modification timestamp (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

GSLB health check configuration and observed status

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
    <td>Unique identifier of the health check</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Optional health check name</td>
</tr>
<tr>
    <td><CopyableCode code="dns_query_name" /></td>
    <td><code>string</code></td>
    <td>Name queried by DNS health checks, required for the DNS type. Null when not set. (wire: dnsQueryName)</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Creation timestamp (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="disabled" /></td>
    <td><code>boolean</code></td>
    <td>Whether check execution is disabled</td>
</tr>
<tr>
    <td><CopyableCode code="dns_record_type" /></td>
    <td><code>string</code></td>
    <td>Record type queried by DNS health checks, required for the DNS type. Null when not set. (A, AAAA, CNAME, MX, TXT) (wire: dnsRecordType)</td>
</tr>
<tr>
    <td><CopyableCode code="failure_threshold" /></td>
    <td><code>integer</code></td>
    <td>Consecutive failures before marking the endpoint unhealthy (wire: failureThreshold)</td>
</tr>
<tr>
    <td><CopyableCode code="fqdn" /></td>
    <td><code>string</code></td>
    <td>FQDN used for the HTTP Host header and TLS SNI. Null when the check targets only ipAddress.</td>
</tr>
<tr>
    <td><CopyableCode code="health_status" /></td>
    <td><code>string</code></td>
    <td>Current endpoint health (HEALTHY, UNHEALTHY, UNKNOWN) (wire: healthStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="iam" /></td>
    <td><code>object</code></td>
    <td>IAM resource metadata</td>
</tr>
<tr>
    <td><CopyableCode code="inverted" /></td>
    <td><code>boolean</code></td>
    <td>Whether health status is inverted</td>
</tr>
<tr>
    <td><CopyableCode code="ip_address" /></td>
    <td><code>string (ipv4)</code></td>
    <td>Public IPv4 or IPv6 endpoint address. Null when the check targets only fqdn. (example: 192.0.2.0) (wire: ipAddress)</td>
</tr>
<tr>
    <td><CopyableCode code="last_checked_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last execution timestamp. Null until the first check has run. (wire: lastCheckedAt)</td>
</tr>
<tr>
    <td><CopyableCode code="last_error" /></td>
    <td><code>string</code></td>
    <td>Error of the most recent check. Null when that check succeeded or no check has run yet. (wire: lastError)</td>
</tr>
<tr>
    <td><CopyableCode code="port" /></td>
    <td><code>integer</code></td>
    <td>Endpoint port, null for protocols that do not use one, such as ICMP</td>
</tr>
<tr>
    <td><CopyableCode code="request_interval" /></td>
    <td><code>integer</code></td>
    <td>Interval between checks, 10 or 30 seconds (wire: requestInterval)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_path" /></td>
    <td><code>string</code></td>
    <td>HTTP request path, required for the HTTP, HTTPS, HTTP_STR_MATCH and HTTPS_STR_MATCH types. Null when not set. (wire: resourcePath)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Resource lifecycle status (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="search_string" /></td>
    <td><code>string</code></td>
    <td>String expected in the HTTP response body, required for the HTTP_STR_MATCH and HTTPS_STR_MATCH types. Null when not set. (wire: searchString)</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Health check protocol (DNS, HTTP, HTTPS, HTTPS_STR_MATCH, HTTP_STR_MATCH, ICMP, TCP)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Last modification timestamp (wire: updatedAt)</td>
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
    <td><a href="#parameter-health_check_id"><code>health_check_id</code></a></td>
    <td></td>
    <td>Get a GSLB health check (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a>, <a href="#parameter-iam_tags"><code>iam_tags</code></a></td>
    <td>List GSLB health checks (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-type"><code>type</code></a></td>
    <td></td>
    <td>Create a GSLB health check (Alpha version)</td>
</tr>
<tr>
    <td><a href="#update"><CopyableCode code="update" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-health_check_id"><code>health_check_id</code></a></td>
    <td></td>
    <td>Update a GSLB health check. Its protocol type is immutable. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-health_check_id"><code>health_check_id</code></a></td>
    <td></td>
    <td>Delete a health check not referenced by any record set (Alpha version)</td>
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
<tr id="parameter-health_check_id">
    <td><CopyableCode code="health_check_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Health check ID (wire: healthCheckId)</td>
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

Get a GSLB health check (Alpha version)

```sql
SELECT
id,
name,
dns_query_name,
created_at,
disabled,
dns_record_type,
failure_threshold,
fqdn,
health_status,
iam,
inverted,
ip_address,
last_checked_at,
last_error,
port,
request_interval,
resource_path,
resource_status,
search_string,
type,
updated_at
FROM ovh.dns.gslb_health_checks
WHERE health_check_id = '{{ health_check_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

List GSLB health checks (Alpha version)

```sql
SELECT
id,
name,
dns_query_name,
created_at,
disabled,
dns_record_type,
failure_threshold,
fqdn,
health_status,
iam,
inverted,
ip_address,
last_checked_at,
last_error,
port,
request_interval,
resource_path,
resource_status,
search_string,
type,
updated_at
FROM ovh.dns.gslb_health_checks
WHERE x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
AND iam_tags = '{{ iam_tags }}'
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

Create a GSLB health check (Alpha version)

```sql
INSERT INTO ovh.dns.gslb_health_checks (
disabled,
dns_query_name,
dns_record_type,
failure_threshold,
fqdn,
inverted,
ip_address,
name,
port,
request_interval,
resource_path,
search_string,
type
)
SELECT 
{{ disabled }},
'{{ dns_query_name }}',
'{{ dns_record_type }}',
{{ failure_threshold }},
'{{ fqdn }}',
{{ inverted }},
'{{ ip_address }}',
'{{ name }}',
{{ port }},
{{ request_interval }},
'{{ resource_path }}',
'{{ search_string }}',
'{{ type }}' /* required */
RETURNING
id,
name,
dns_query_name,
created_at,
disabled,
dns_record_type,
failure_threshold,
fqdn,
health_status,
inverted,
ip_address,
last_checked_at,
last_error,
port,
request_interval,
resource_path,
resource_status,
search_string,
type,
updated_at
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: gslb_health_checks
  props:
    - name: disabled
      value: {{ disabled }}
      description: |
        Disable execution. Defaults to false.
    - name: dns_query_name
      value: "{{ dns_query_name }}"
      description: |
        Name queried by DNS health checks
    - name: dns_record_type
      value: "{{ dns_record_type }}"
      description: |
        Record type queried by DNS health checks
      valid_values: ['A', 'AAAA', 'CNAME', 'MX', 'TXT']
    - name: failure_threshold
      value: {{ failure_threshold }}
      description: |
        Consecutive failures from 1 to 10. Defaults to 3.
    - name: fqdn
      value: "{{ fqdn }}"
      description: |
        FQDN for the HTTP Host header and TLS SNI
    - name: inverted
      value: {{ inverted }}
      description: |
        Invert health status. Defaults to false.
    - name: ip_address
      value: "{{ ip_address }}"
      description: |
        Public IPv4 or IPv6 endpoint address. Private and loopback addresses are rejected. Required for ICMP, and for other protocols unless fqdn is set.
    - name: name
      value: "{{ name }}"
      description: |
        Optional name. At most 255 characters.
    - name: port
      value: {{ port }}
      description: |
        Endpoint port from 1 to 65535 when required by the protocol
    - name: request_interval
      value: {{ request_interval }}
      description: |
        Interval of 10 or 30 seconds. Defaults to 30.
    - name: resource_path
      value: "{{ resource_path }}"
      description: |
        HTTP request path starting with /. At most 255 characters.
    - name: search_string
      value: "{{ search_string }}"
      description: |
        Expected response text for HTTP_STR_MATCH or HTTPS_STR_MATCH
    - name: type
      value: "{{ type }}"
      description: |
        Health check protocol. Immutable after creation.
      valid_values: ['DNS', 'HTTP', 'HTTPS', 'HTTPS_STR_MATCH', 'HTTP_STR_MATCH', 'ICMP', 'TCP']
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

Update a GSLB health check. Its protocol type is immutable. (Alpha version)

```sql
UPDATE ovh.dns.gslb_health_checks
SET 
disabled = {{ disabled }},
dns_query_name = '{{ dns_query_name }}',
dns_record_type = '{{ dns_record_type }}',
failure_threshold = {{ failure_threshold }},
fqdn = '{{ fqdn }}',
inverted = {{ inverted }},
ip_address = '{{ ip_address }}',
name = '{{ name }}',
port = {{ port }},
request_interval = {{ request_interval }},
resource_path = '{{ resource_path }}',
search_string = '{{ search_string }}'
WHERE 
health_check_id = '{{ health_check_id }}' --required
RETURNING
id,
name,
dns_query_name,
created_at,
disabled,
dns_record_type,
failure_threshold,
fqdn,
health_status,
inverted,
ip_address,
last_checked_at,
last_error,
port,
request_interval,
resource_path,
resource_status,
search_string,
type,
updated_at;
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

Delete a health check not referenced by any record set (Alpha version)

```sql
DELETE FROM ovh.dns.gslb_health_checks
WHERE health_check_id = '{{ health_check_id }}' --required
;
```
</TabItem>
</Tabs>
