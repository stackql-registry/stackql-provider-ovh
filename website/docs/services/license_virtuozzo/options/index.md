--- 
title: options
hide_title: false
hide_table_of_contents: false
keywords:
  - options
  - license_virtuozzo
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the options resource in the ovh license_virtuozzo service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>options</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="options" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.license_virtuozzo.options" /></td></tr>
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
    <td><CopyableCode code="amount" /></td>
    <td><code>string</code></td>
    <td>Quantity or corresponding label of the designated option enabled on your license</td>
</tr>
<tr>
    <td><CopyableCode code="can_be_deleted" /></td>
    <td><code>boolean</code></td>
    <td>Specifies whether this option can be released or not (wire: canBeDeleted)</td>
</tr>
<tr>
    <td><CopyableCode code="expiration_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>This option expiration date (wire: expirationDate)</td>
</tr>
<tr>
    <td><CopyableCode code="label" /></td>
    <td><code>string</code></td>
    <td>This option designation (ANTISPAM_SPAMASSASSIN, ANTIVIRUS_DRWEB, ANTIVIRUS_KASPERSKY, DOMAINS, LANGUAGE_PACK, POWERPACK, SQL_SERVER, VIRTUOZZO_CONTAINERS)</td>
</tr>
<tr>
    <td><CopyableCode code="version" /></td>
    <td><code>string</code></td>
    <td>This option related version</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Your License options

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
    <td><CopyableCode code="amount" /></td>
    <td><code>string</code></td>
    <td>Quantity or corresponding label of the designated option enabled on your license</td>
</tr>
<tr>
    <td><CopyableCode code="can_be_deleted" /></td>
    <td><code>boolean</code></td>
    <td>Specifies whether this option can be released or not (wire: canBeDeleted)</td>
</tr>
<tr>
    <td><CopyableCode code="expiration_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>This option expiration date (wire: expirationDate)</td>
</tr>
<tr>
    <td><CopyableCode code="label" /></td>
    <td><code>string</code></td>
    <td>This option designation (ANTISPAM_SPAMASSASSIN, ANTIVIRUS_DRWEB, ANTIVIRUS_KASPERSKY, DOMAINS, LANGUAGE_PACK, POWERPACK, SQL_SERVER, VIRTUOZZO_CONTAINERS)</td>
</tr>
<tr>
    <td><CopyableCode code="version" /></td>
    <td><code>string</code></td>
    <td>This option related version</td>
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
    <td><a href="#parameter-label"><code>label</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get an option of a license. Returns the label, version, quantity, expiration date and whether the option can be released.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-label"><code>label</code></a>, <a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List the options of a Virtuozzo license. Returns the labels of the options attached to the license; get an option for its version, quantity and expiration date.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-label"><code>label</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Release an option from a license. Removes the option from the license and returns the task that performs the release.</td>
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
<tr id="parameter-label">
    <td><CopyableCode code="label" /></td>
    <td><code>string</code></td>
    <td>This option designation</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>The name of your Virtuozzo license (wire: serviceName)</td>
</tr>
<tr id="parameter-label">
    <td><CopyableCode code="label" /></td>
    <td><code>string</code></td>
    <td>Filter the value of label property (=)</td>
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

Get an option of a license. Returns the label, version, quantity, expiration date and whether the option can be released.

```sql
SELECT
amount,
can_be_deleted,
expiration_date,
label,
version
FROM ovh.license_virtuozzo.options
WHERE label = '{{ label }}' -- required
AND service_name = '{{ service_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

List the options of a Virtuozzo license. Returns the labels of the options attached to the license; get an option for its version, quantity and expiration date.

```sql
SELECT
amount,
can_be_deleted,
expiration_date,
label,
version
FROM ovh.license_virtuozzo.options
WHERE service_name = '{{ service_name }}' -- required
AND label = '{{ label }}'
AND x_pagination_mode = '{{ x_pagination_mode }}'
;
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

Release an option from a license. Removes the option from the license and returns the task that performs the release.

```sql
DELETE FROM ovh.license_virtuozzo.options
WHERE label = '{{ label }}' --required
AND service_name = '{{ service_name }}' --required
;
```
</TabItem>
</Tabs>
