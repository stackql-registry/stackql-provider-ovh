--- 
title: line_tones
hide_title: false
hide_table_of_contents: false
keywords:
  - line_tones
  - telephony
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the line_tones resource in the ovh telephony service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>line_tones</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="line_tones" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.telephony.line_tones" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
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
    <td><CopyableCode code="call_waiting" /></td>
    <td><code>string</code></td>
    <td>Tone played when caller is waiting in queue (Custom sound, None) (wire: callWaiting)</td>
</tr>
<tr>
    <td><CopyableCode code="end_call" /></td>
    <td><code>string</code></td>
    <td>Tone played when callee is ending call (Custom sound, None) (wire: endCall)</td>
</tr>
<tr>
    <td><CopyableCode code="on_hold" /></td>
    <td><code>string</code></td>
    <td>Tone played when caller is put on hold (Custom sound, None, Predefined 1, Predefined 2) (wire: onHold)</td>
</tr>
<tr>
    <td><CopyableCode code="ringback" /></td>
    <td><code>string</code></td>
    <td>Ringback tone (Custom sound, None)</td>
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
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get the tones. Returns the tones of the line: ringback, on hold, call waiting and end of call. Each tone is a default sound, none or a custom sound.</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Update the tones. Updates the tones of the line: ringback, on hold, call waiting and end of call. Custom sounds are uploaded with the tone upload call.</td>
</tr>
<tr>
    <td><a href="#tone_upload"><CopyableCode code="tone_upload" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-billingAccount"><code>billingAccount</code></a>, <a href="#parameter-serviceName"><code>serviceName</code></a>, <a href="#parameter-type"><code>type</code></a></td>
    <td></td>
    <td>Upload a tone. Uploads a sound file to use as a tone: ringback, on hold, call waiting or closure. The file is given by a /me/document ID or a URL. Returns the task that tracks the upload.</td>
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
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

Get the tones. Returns the tones of the line: ringback, on hold, call waiting and end of call. Each tone is a default sound, none or a custom sound.

```sql
SELECT
call_waiting,
end_call,
on_hold,
ringback
FROM ovh.telephony.line_tones
WHERE billing_account = '{{ billing_account }}' -- required
AND service_name = '{{ service_name }}' -- required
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

Update the tones. Updates the tones of the line: ringback, on hold, call waiting and end of call. Custom sounds are uploaded with the tone upload call.

```sql
REPLACE ovh.telephony.line_tones
SET 
call_waiting = '{{ call_waiting }}',
end_call = '{{ end_call }}',
on_hold = '{{ on_hold }}',
ringback = '{{ ringback }}'
WHERE 
billing_account = '{{ billing_account }}' --required
AND service_name = '{{ service_name }}' --required;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="tone_upload"
    values={[
        { label: 'tone_upload', value: 'tone_upload' }
    ]}
>
<TabItem value="tone_upload">

Upload a tone. Uploads a sound file to use as a tone: ringback, on hold, call waiting or closure. The file is given by a /me/document ID or a URL. Returns the task that tracks the upload.

```sql
EXEC ovh.telephony.line_tones.tone_upload 
@billingAccount='{{ billingAccount }}' --required, 
@serviceName='{{ serviceName }}' --required 
@@json=
'{
"documentId": "{{ documentId }}", 
"type": "{{ type }}", 
"url": "{{ url }}"
}'
;
```
</TabItem>
</Tabs>
