--- 
title: voicemail_greetings
hide_title: false
hide_table_of_contents: false
keywords:
  - voicemail_greetings
  - telephony
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the voicemail_greetings resource in the ovh telephony service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>voicemail_greetings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="voicemail_greetings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.telephony.voicemail_greetings" /></td></tr>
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
    <td><code>integer</code></td>
    <td>Uniq customized greeting identifier</td>
</tr>
<tr>
    <td><CopyableCode code="callee" /></td>
    <td><code>string (phone-number)</code></td>
    <td>Callee number in international format</td>
</tr>
<tr>
    <td><CopyableCode code="dir" /></td>
    <td><code>string</code></td>
    <td>Customized greeting voicemail directory (busy, greet, temp, unavail)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Voicemail greeting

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
    <td><code>integer</code></td>
    <td>Uniq customized greeting identifier</td>
</tr>
<tr>
    <td><CopyableCode code="callee" /></td>
    <td><code>string (phone-number)</code></td>
    <td>Callee number in international format</td>
</tr>
<tr>
    <td><CopyableCode code="dir" /></td>
    <td><code>string</code></td>
    <td>Customized greeting voicemail directory (busy, greet, temp, unavail)</td>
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
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-id"><code>id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get a greeting. Returns the custom greeting: its identifier, the callee number and the greeting folder (unavail, busy, greet or temp).</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-dir"><code>dir</code></a>, <a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List greetings. Returns the identifiers of the custom greetings of the voicemail, filtered by folder. Greetings can also be added with this route.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-dir"><code>dir</code></a>, <a href="#parameter-document_id"><code>document_id</code></a></td>
    <td></td>
    <td>Upload a greeting. Uploads a sound file from /me/document as a custom greeting, in the given greeting folder. Returns the task identifier.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-id"><code>id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Delete a greeting. Deletes the custom greeting. It is no longer played to callers who reach the voicemail.</td>
</tr>
<tr>
    <td><a href="#move"><CopyableCode code="move" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-billingAccount"><code>billingAccount</code></a>, <a href="#parameter-id"><code>id</code></a>, <a href="#parameter-serviceName"><code>serviceName</code></a>, <a href="#parameter-dir"><code>dir</code></a></td>
    <td></td>
    <td>Move a greeting. Moves the greeting to another greeting folder: unavail, busy, greet or temp. The folder sets when the greeting is played.</td>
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
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>integer</code></td>
    <td>Id of the object</td>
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
<tr id="parameter-dir">
    <td><CopyableCode code="dir" /></td>
    <td><code>string</code></td>
    <td>Filter the value of dir property (=)</td>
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

Get a greeting. Returns the custom greeting: its identifier, the callee number and the greeting folder (unavail, busy, greet or temp).

```sql
SELECT
id,
callee,
dir
FROM ovh.telephony.voicemail_greetings
WHERE billing_account = '{{ billing_account }}' -- required
AND id = '{{ id }}' -- required
AND service_name = '{{ service_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

List greetings. Returns the identifiers of the custom greetings of the voicemail, filtered by folder. Greetings can also be added with this route.

```sql
SELECT
id,
callee,
dir
FROM ovh.telephony.voicemail_greetings
WHERE billing_account = '{{ billing_account }}' -- required
AND service_name = '{{ service_name }}' -- required
AND dir = '{{ dir }}'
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

Upload a greeting. Uploads a sound file from /me/document as a custom greeting, in the given greeting folder. Returns the task identifier.

```sql
INSERT INTO ovh.telephony.voicemail_greetings (
dir,
document_id,
billing_account,
service_name
)
SELECT 
'{{ dir }}' /* required */,
'{{ document_id }}' /* required */,
'{{ billing_account }}',
'{{ service_name }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: voicemail_greetings
  props:
    - name: billing_account
      value: "{{ billing_account }}"
      description: Required parameter for the voicemail_greetings resource.
    - name: service_name
      value: "{{ service_name }}"
      description: Required parameter for the voicemail_greetings resource.
    - name: dir
      value: "{{ dir }}"
      description: |
        Folder type
      valid_values: ['busy', 'greet', 'temp', 'unavail']
    - name: document_id
      value: "{{ document_id }}"
      description: |
        Get the /me/document uuid generated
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

Delete a greeting. Deletes the custom greeting. It is no longer played to callers who reach the voicemail.

```sql
DELETE FROM ovh.telephony.voicemail_greetings
WHERE billing_account = '{{ billing_account }}' --required
AND id = '{{ id }}' --required
AND service_name = '{{ service_name }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="move"
    values={[
        { label: 'move', value: 'move' }
    ]}
>
<TabItem value="move">

Move a greeting. Moves the greeting to another greeting folder: unavail, busy, greet or temp. The folder sets when the greeting is played.

```sql
EXEC ovh.telephony.voicemail_greetings.move 
@billingAccount='{{ billingAccount }}' --required, 
@id='{{ id }}' --required, 
@serviceName='{{ serviceName }}' --required 
@@json=
'{
"dir": "{{ dir }}"
}'
;
```
</TabItem>
</Tabs>
