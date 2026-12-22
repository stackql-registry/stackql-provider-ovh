--- 
title: line_phone_phonebooks
hide_title: false
hide_table_of_contents: false
keywords:
  - line_phone_phonebooks
  - telephony
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the line_phone_phonebooks resource in the ovh telephony service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>line_phone_phonebooks</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="line_phone_phonebooks" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.telephony.line_phone_phonebooks" /></td></tr>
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
    <td>Phonebook name</td>
</tr>
<tr>
    <td><CopyableCode code="book_key" /></td>
    <td><code>string</code></td>
    <td>Identifier of the phonebook (wire: bookKey)</td>
</tr>
<tr>
    <td><CopyableCode code="is_readonly" /></td>
    <td><code>boolean</code></td>
    <td>Set if phonebook is readonly (wire: isReadonly)</td>
</tr>
<tr>
    <td><CopyableCode code="phone_key" /></td>
    <td><code>string</code></td>
    <td>Phone key identifier between the phone and phonebooks (wire: phoneKey)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Phone book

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
    <td>Phonebook name</td>
</tr>
<tr>
    <td><CopyableCode code="book_key" /></td>
    <td><code>string</code></td>
    <td>Identifier of the phonebook (wire: bookKey)</td>
</tr>
<tr>
    <td><CopyableCode code="is_readonly" /></td>
    <td><code>boolean</code></td>
    <td>Set if phonebook is readonly (wire: isReadonly)</td>
</tr>
<tr>
    <td><CopyableCode code="phone_key" /></td>
    <td><code>string</code></td>
    <td>Phone key identifier between the phone and phonebooks (wire: phoneKey)</td>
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
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-book_key"><code>book_key</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get a phonebook. Returns the phonebook of the phone: name, identifier (bookKey), phone key and whether it is read-only.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List phonebooks. Returns the identifiers (bookKey) of the phonebooks of the phone. Check first that the phone supports phonebooks.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-name"><code>name</code></a></td>
    <td></td>
    <td>Create a phonebook. Creates a phonebook on the phone of the line, if the phone supports phonebooks. Returns its identifier (bookKey).</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-book_key"><code>book_key</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Update a phonebook. Updates the name of the phonebook of the phone. Contacts are updated one by one with the phonebookContact route.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-book_key"><code>book_key</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Delete a phonebook. Deletes the phonebook of the phone and its contacts. Export the contacts first to keep a copy.</td>
</tr>
<tr>
    <td><a href="#import"><CopyableCode code="import" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-billingAccount"><code>billingAccount</code></a>, <a href="#parameter-bookKey"><code>bookKey</code></a>, <a href="#parameter-serviceName"><code>serviceName</code></a>, <a href="#parameter-documentId"><code>documentId</code></a></td>
    <td></td>
    <td>Import contacts. Imports contacts into the phonebook from an Excel (.xls, .xlsx) or CSV file in /me/document. Returns the task that performs the import.</td>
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
<tr id="parameter-billingAccount">
    <td><CopyableCode code="billingAccount" /></td>
    <td><code>string</code></td>
    <td>The name of your billingAccount</td>
</tr>
<tr id="parameter-billing_account">
    <td><CopyableCode code="billing_account" /></td>
    <td><code>string</code></td>
    <td>The name of your billingAccount (wire: billingAccount)</td>
</tr>
<tr id="parameter-bookKey">
    <td><CopyableCode code="bookKey" /></td>
    <td><code>string</code></td>
    <td>Identifier of the phonebook</td>
</tr>
<tr id="parameter-book_key">
    <td><CopyableCode code="book_key" /></td>
    <td><code>string</code></td>
    <td>Identifier of the phonebook (wire: bookKey)</td>
</tr>
<tr id="parameter-serviceName">
    <td><CopyableCode code="serviceName" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td> (wire: serviceName)</td>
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

Get a phonebook. Returns the phonebook of the phone: name, identifier (bookKey), phone key and whether it is read-only.

```sql
SELECT
name,
book_key,
is_readonly,
phone_key
FROM ovh.telephony.line_phone_phonebooks
WHERE billing_account = '{{ billing_account }}' -- required
AND book_key = '{{ book_key }}' -- required
AND service_name = '{{ service_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

List phonebooks. Returns the identifiers (bookKey) of the phonebooks of the phone. Check first that the phone supports phonebooks.

```sql
SELECT
name,
book_key,
is_readonly,
phone_key
FROM ovh.telephony.line_phone_phonebooks
WHERE billing_account = '{{ billing_account }}' -- required
AND service_name = '{{ service_name }}' -- required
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

Create a phonebook. Creates a phonebook on the phone of the line, if the phone supports phonebooks. Returns its identifier (bookKey).

```sql
INSERT INTO ovh.telephony.line_phone_phonebooks (
name,
billing_account,
service_name
)
SELECT 
'{{ name }}' /* required */,
'{{ billing_account }}',
'{{ service_name }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: line_phone_phonebooks
  props:
    - name: billing_account
      value: "{{ billing_account }}"
      description: Required parameter for the line_phone_phonebooks resource.
    - name: service_name
      value: "{{ service_name }}"
      description: Required parameter for the line_phone_phonebooks resource.
    - name: name
      value: "{{ name }}"
      description: |
        Name of the wanted phonebook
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

Update a phonebook. Updates the name of the phonebook of the phone. Contacts are updated one by one with the phonebookContact route.

```sql
REPLACE ovh.telephony.line_phone_phonebooks
SET 
is_readonly = {{ is_readonly }},
name = '{{ name }}'
WHERE 
billing_account = '{{ billing_account }}' --required
AND book_key = '{{ book_key }}' --required
AND service_name = '{{ service_name }}' --required;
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

Delete a phonebook. Deletes the phonebook of the phone and its contacts. Export the contacts first to keep a copy.

```sql
DELETE FROM ovh.telephony.line_phone_phonebooks
WHERE billing_account = '{{ billing_account }}' --required
AND book_key = '{{ book_key }}' --required
AND service_name = '{{ service_name }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="import"
    values={[
        { label: 'import', value: 'import' }
    ]}
>
<TabItem value="import">

Import contacts. Imports contacts into the phonebook from an Excel (.xls, .xlsx) or CSV file in /me/document. Returns the task that performs the import.

```sql
EXEC ovh.telephony.line_phone_phonebooks.import 
@billingAccount='{{ billingAccount }}' --required, 
@bookKey='{{ bookKey }}' --required, 
@serviceName='{{ serviceName }}' --required 
@@json=
'{
"documentId": "{{ documentId }}"
}'
;
```
</TabItem>
</Tabs>
