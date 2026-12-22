--- 
title: api_oauth2_clients
hide_title: false
hide_table_of_contents: false
keywords:
  - api_oauth2_clients
  - me
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the api_oauth2_clients resource in the ovh me service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>api_oauth2_clients</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="api_oauth2_clients" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.me.api_oauth2_clients" /></td></tr>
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
    <td>client's name</td>
</tr>
<tr>
    <td><CopyableCode code="client_id" /></td>
    <td><code>string</code></td>
    <td>client's client_id (wire: clientId)</td>
</tr>
<tr>
    <td><CopyableCode code="callback_urls" /></td>
    <td><code>array</code></td>
    <td>allowed callback urls (wire: callbackUrls)</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>client's creation date (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td>client's description</td>
</tr>
<tr>
    <td><CopyableCode code="flow" /></td>
    <td><code>string</code></td>
    <td>oAuth2's flow (AUTHORIZATION_CODE, CLIENT_CREDENTIALS)</td>
</tr>
<tr>
    <td><CopyableCode code="identity" /></td>
    <td><code>string</code></td>
    <td>associated IAM identity</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

An oAuth2 Client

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
    <td>client's name</td>
</tr>
<tr>
    <td><CopyableCode code="client_id" /></td>
    <td><code>string</code></td>
    <td>client's client_id (wire: clientId)</td>
</tr>
<tr>
    <td><CopyableCode code="callback_urls" /></td>
    <td><code>array</code></td>
    <td>allowed callback urls (wire: callbackUrls)</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>client's creation date (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td>client's description</td>
</tr>
<tr>
    <td><CopyableCode code="flow" /></td>
    <td><code>string</code></td>
    <td>oAuth2's flow (AUTHORIZATION_CODE, CLIENT_CREDENTIALS)</td>
</tr>
<tr>
    <td><CopyableCode code="identity" /></td>
    <td><code>string</code></td>
    <td>associated IAM identity</td>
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
    <td><a href="#parameter-client_id"><code>client_id</code></a></td>
    <td></td>
    <td>(Beta version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List oAuth2 clients (Beta version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-description"><code>description</code></a>, <a href="#parameter-flow"><code>flow</code></a>, <a href="#parameter-name"><code>name</code></a></td>
    <td></td>
    <td>Create a new oauth2 client (Beta version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-client_id"><code>client_id</code></a></td>
    <td></td>
    <td>(Beta version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-client_id"><code>client_id</code></a></td>
    <td></td>
    <td>Delete an oAuth2 client (Beta version)</td>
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
<tr id="parameter-client_id">
    <td><CopyableCode code="client_id" /></td>
    <td><code>string</code></td>
    <td>Client ID (wire: clientId)</td>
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

(Beta version)

```sql
SELECT
name,
client_id,
callback_urls,
created_at,
description,
flow,
identity
FROM ovh.me.api_oauth2_clients
WHERE client_id = '{{ client_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

List oAuth2 clients (Beta version)

```sql
SELECT
name,
client_id,
callback_urls,
created_at,
description,
flow,
identity
FROM ovh.me.api_oauth2_clients
WHERE x_pagination_mode = '{{ x_pagination_mode }}'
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

Create a new oauth2 client (Beta version)

```sql
INSERT INTO ovh.me.api_oauth2_clients (
callback_urls,
description,
flow,
name
)
SELECT 
'{{ callback_urls }}',
'{{ description }}' /* required */,
'{{ flow }}' /* required */,
'{{ name }}' /* required */
RETURNING
client_id,
client_secret
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: api_oauth2_clients
  props:
    - name: callback_urls
      value:
        - "{{ callback_urls }}"
      description: |
        allowed callback urls
    - name: description
      value: "{{ description }}"
      description: |
        client's description
    - name: flow
      value: "{{ flow }}"
      description: |
        oAuth2's flow
      valid_values: ['AUTHORIZATION_CODE', 'CLIENT_CREDENTIALS']
    - name: name
      value: "{{ name }}"
      description: |
        client's name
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

(Beta version)

```sql
REPLACE ovh.me.api_oauth2_clients
SET 
callback_urls = '{{ callback_urls }}',
description = '{{ description }}',
name = '{{ name }}'
WHERE 
client_id = '{{ client_id }}' --required;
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

Delete an oAuth2 client (Beta version)

```sql
DELETE FROM ovh.me.api_oauth2_clients
WHERE client_id = '{{ client_id }}' --required
;
```
</TabItem>
</Tabs>
