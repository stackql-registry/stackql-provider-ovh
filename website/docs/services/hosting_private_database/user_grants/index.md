--- 
title: user_grants
hide_title: false
hide_table_of_contents: false
keywords:
  - user_grants
  - hosting_private_database
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the user_grants resource in the ovh hosting_private_database service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>user_grants</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="user_grants" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.hosting_private_database.user_grants" /></td></tr>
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
    <td><CopyableCode code="database_name" /></td>
    <td><code>string</code></td>
    <td>Dump of this database name (wire: databaseName)</td>
</tr>
<tr>
    <td><CopyableCode code="creation_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Automatic deletion date of the dump (wire: creationDate)</td>
</tr>
<tr>
    <td><CopyableCode code="grant" /></td>
    <td><code>string</code></td>
    <td>Grant set (admin, none, overquota_admin, overquota_rw, ro, rw)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Grant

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
    <td><CopyableCode code="database_name" /></td>
    <td><code>string</code></td>
    <td>Dump of this database name (wire: databaseName)</td>
</tr>
<tr>
    <td><CopyableCode code="creation_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Automatic deletion date of the dump (wire: creationDate)</td>
</tr>
<tr>
    <td><CopyableCode code="grant" /></td>
    <td><code>string</code></td>
    <td>Grant set (admin, none, overquota_admin, overquota_rw, ro, rw)</td>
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
    <td><a href="#parameter-database_name"><code>database_name</code></a>, <a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-user_name"><code>user_name</code></a></td>
    <td></td>
    <td>Returns the rights of the user on the database and the creation date of the grant.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-user_name"><code>user_name</code></a></td>
    <td><a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>Returns the names of the databases the user has a grant on.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-user_name"><code>user_name</code></a>, <a href="#parameter-database_name"><code>database_name</code></a>, <a href="#parameter-grant"><code>grant</code></a></td>
    <td></td>
    <td>Grants the user rights on a database. Returns a task to follow the change.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-database_name"><code>database_name</code></a>, <a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-user_name"><code>user_name</code></a></td>
    <td></td>
    <td>Revokes the rights of the user on the database. The user and the database are kept.</td>
</tr>
<tr>
    <td><a href="#update"><CopyableCode code="update" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-databaseName"><code>databaseName</code></a>, <a href="#parameter-serviceName"><code>serviceName</code></a>, <a href="#parameter-userName"><code>userName</code></a>, <a href="#parameter-grant"><code>grant</code></a></td>
    <td></td>
    <td>Changes the rights of the user on the database. Returns a task to follow the change.</td>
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
<tr id="parameter-databaseName">
    <td><CopyableCode code="databaseName" /></td>
    <td><code>string</code></td>
    <td>Database name</td>
</tr>
<tr id="parameter-database_name">
    <td><CopyableCode code="database_name" /></td>
    <td><code>string</code></td>
    <td>Database name (wire: databaseName)</td>
</tr>
<tr id="parameter-serviceName">
    <td><CopyableCode code="serviceName" /></td>
    <td><code>string</code></td>
    <td>Service name</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>Service name (wire: serviceName)</td>
</tr>
<tr id="parameter-userName">
    <td><CopyableCode code="userName" /></td>
    <td><code>string</code></td>
    <td>User name</td>
</tr>
<tr id="parameter-user_name">
    <td><CopyableCode code="user_name" /></td>
    <td><code>string</code></td>
    <td>User name (wire: userName)</td>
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

Returns the rights of the user on the database and the creation date of the grant.

```sql
SELECT
database_name,
creation_date,
grant
FROM ovh.hosting_private_database.user_grants
WHERE database_name = '{{ database_name }}' -- required
AND service_name = '{{ service_name }}' -- required
AND user_name = '{{ user_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

Returns the names of the databases the user has a grant on.

```sql
SELECT
database_name,
creation_date,
grant
FROM ovh.hosting_private_database.user_grants
WHERE service_name = '{{ service_name }}' -- required
AND user_name = '{{ user_name }}' -- required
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

Grants the user rights on a database. Returns a task to follow the change.

```sql
INSERT INTO ovh.hosting_private_database.user_grants (
database_name,
grant,
service_name,
user_name
)
SELECT 
'{{ database_name }}' /* required */,
'{{ grant }}' /* required */,
'{{ service_name }}',
'{{ user_name }}'
RETURNING
id,
dump_id,
database_name,
user_name,
done_date,
function,
last_update,
start_date,
status
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: user_grants
  props:
    - name: service_name
      value: "{{ service_name }}"
      description: Required parameter for the user_grants resource.
    - name: user_name
      value: "{{ user_name }}"
      description: Required parameter for the user_grants resource.
    - name: database_name
      value: "{{ database_name }}"
      description: |
        Database name where add grant
    - name: grant
      value: "{{ grant }}"
      description: |
        Grant on a database for a specific user
      valid_values: ['admin', 'none', 'overquota_admin', 'overquota_rw', 'ro', 'rw']
`}</CodeBlock>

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

Revokes the rights of the user on the database. The user and the database are kept.

```sql
DELETE FROM ovh.hosting_private_database.user_grants
WHERE database_name = '{{ database_name }}' --required
AND service_name = '{{ service_name }}' --required
AND user_name = '{{ user_name }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="update"
    values={[
        { label: 'update', value: 'update' }
    ]}
>
<TabItem value="update">

Changes the rights of the user on the database. Returns a task to follow the change.

```sql
EXEC ovh.hosting_private_database.user_grants.update 
@databaseName='{{ databaseName }}' --required, 
@serviceName='{{ serviceName }}' --required, 
@userName='{{ userName }}' --required 
@@json=
'{
"grant": "{{ grant }}"
}'
;
```
</TabItem>
</Tabs>
