--- 
title: account_migrate_destination_email_addresses
hide_title: false
hide_table_of_contents: false
keywords:
  - account_migrate_destination_email_addresses
  - email_domain
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the account_migrate_destination_email_addresses resource in the ovh email_domain service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>account_migrate_destination_email_addresses</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="account_migrate_destination_email_addresses" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.email_domain.account_migrate_destination_email_addresses" /></td></tr>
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
    <td><CopyableCode code="destination_email_address" /></td>
    <td><code>string</code></td>
    <td>Destination account name (wire: destinationEmailAddress)</td>
</tr>
<tr>
    <td><CopyableCode code="quota" /></td>
    <td><code>integer</code></td>
    <td>Account maximum size</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Migration account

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
    <td><CopyableCode code="destination_email_address" /></td>
    <td><code>string</code></td>
    <td>Destination account name (wire: destinationEmailAddress)</td>
</tr>
<tr>
    <td><CopyableCode code="quota" /></td>
    <td><code>integer</code></td>
    <td>Account maximum size</td>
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
    <td><a href="#parameter-account_name"><code>account_name</code></a>, <a href="#parameter-destination_email_address"><code>destination_email_address</code></a>, <a href="#parameter-destination_service_name"><code>destination_service_name</code></a>, <a href="#parameter-domain"><code>domain</code></a></td>
    <td></td>
    <td>Get a destination email account. Returns the email address and maximum size of the destination account. (Beta version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-account_name"><code>account_name</code></a>, <a href="#parameter-destination_service_name"><code>destination_service_name</code></a>, <a href="#parameter-domain"><code>domain</code></a></td>
    <td><a href="#parameter-quota"><code>quota</code></a>, <a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List destination email accounts. Returns the email addresses of the destination service the email account can be migrated to. Filter them by minimum size with `quota`. (Beta version)</td>
</tr>
<tr>
    <td><a href="#migrate"><CopyableCode code="migrate" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-accountName"><code>accountName</code></a>, <a href="#parameter-destinationEmailAddress"><code>destinationEmailAddress</code></a>, <a href="#parameter-destinationServiceName"><code>destinationServiceName</code></a>, <a href="#parameter-domain"><code>domain</code></a>, <a href="#parameter-password"><code>password</code></a></td>
    <td></td>
    <td>Migrate an email account. Migrates the email account to the destination account and returns the task. `password` is the new password used for the migration. (Beta version)</td>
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
<tr id="parameter-accountName">
    <td><CopyableCode code="accountName" /></td>
    <td><code>string</code></td>
    <td>Name of account</td>
</tr>
<tr id="parameter-account_name">
    <td><CopyableCode code="account_name" /></td>
    <td><code>string</code></td>
    <td>Name of account (wire: accountName)</td>
</tr>
<tr id="parameter-api_host">
    <td><CopyableCode code="api_host" /></td>
    <td><code>string</code></td>
    <td>The OVHcloud API host. Selected by OVH_ENDPOINT (ovh-eu, ovh-ca or ovh-us; default ovh-eu). (default: api.eu.ovhcloud.com, x-stackQL-envVarSelector: &#123;"envVar":"OVH_ENDPOINT","default":"ovh-eu","values":&#123;"ovh-eu":"api.eu.ovhcloud.com","ovh-ca":"api.ca.ovhcloud.com","ovh-us":"api.us.ovhcloud.com"&#125;&#125;)</td>
</tr>
<tr id="parameter-destinationEmailAddress">
    <td><CopyableCode code="destinationEmailAddress" /></td>
    <td><code>string</code></td>
    <td>Destination account name</td>
</tr>
<tr id="parameter-destinationServiceName">
    <td><CopyableCode code="destinationServiceName" /></td>
    <td><code>string</code></td>
    <td>Service name allowed as migration destination</td>
</tr>
<tr id="parameter-destination_email_address">
    <td><CopyableCode code="destination_email_address" /></td>
    <td><code>string</code></td>
    <td>Destination account name (wire: destinationEmailAddress)</td>
</tr>
<tr id="parameter-destination_service_name">
    <td><CopyableCode code="destination_service_name" /></td>
    <td><code>string</code></td>
    <td>Service name allowed as migration destination (wire: destinationServiceName)</td>
</tr>
<tr id="parameter-domain">
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td>Name of your domain name</td>
</tr>
<tr id="parameter-quota">
    <td><CopyableCode code="quota" /></td>
    <td><code>integer</code></td>
    <td>Account maximum size</td>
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

Get a destination email account. Returns the email address and maximum size of the destination account. (Beta version)

```sql
SELECT
destination_email_address,
quota
FROM ovh.email_domain.account_migrate_destination_email_addresses
WHERE account_name = '{{ account_name }}' -- required
AND destination_email_address = '{{ destination_email_address }}' -- required
AND destination_service_name = '{{ destination_service_name }}' -- required
AND domain = '{{ domain }}' -- required
;
```
</TabItem>
<TabItem value="list">

List destination email accounts. Returns the email addresses of the destination service the email account can be migrated to. Filter them by minimum size with `quota`. (Beta version)

```sql
SELECT
destination_email_address,
quota
FROM ovh.email_domain.account_migrate_destination_email_addresses
WHERE account_name = '{{ account_name }}' -- required
AND destination_service_name = '{{ destination_service_name }}' -- required
AND domain = '{{ domain }}' -- required
AND quota = '{{ quota }}'
AND x_pagination_mode = '{{ x_pagination_mode }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="migrate"
    values={[
        { label: 'migrate', value: 'migrate' }
    ]}
>
<TabItem value="migrate">

Migrate an email account. Migrates the email account to the destination account and returns the task. `password` is the new password used for the migration. (Beta version)

```sql
EXEC ovh.email_domain.account_migrate_destination_email_addresses.migrate 
@accountName='{{ accountName }}' --required, 
@destinationEmailAddress='{{ destinationEmailAddress }}' --required, 
@destinationServiceName='{{ destinationServiceName }}' --required, 
@domain='{{ domain }}' --required 
@@json=
'{
"password": "{{ password }}"
}'
;
```
</TabItem>
</Tabs>
