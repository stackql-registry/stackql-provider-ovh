--- 
title: conference_settings
hide_title: false
hide_table_of_contents: false
keywords:
  - conference_settings
  - telephony
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the conference_settings resource in the ovh telephony service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>conference_settings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="conference_settings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.telephony.conference_settings" /></td></tr>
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
    <td><CopyableCode code="announce_sound_id" /></td>
    <td><code>integer</code></td>
    <td>The announce sound id (wire: announceSoundId)</td>
</tr>
<tr>
    <td><CopyableCode code="announce_file" /></td>
    <td><code>boolean</code></td>
    <td>Whether announce file is played before entrance (wire: announceFile)</td>
</tr>
<tr>
    <td><CopyableCode code="announce_filename" /></td>
    <td><code>string</code></td>
    <td>The announce file name (wire: announceFilename)</td>
</tr>
<tr>
    <td><CopyableCode code="anonymous_rejection" /></td>
    <td><code>boolean</code></td>
    <td>Whether anonymous participants are allowed (wire: anonymousRejection)</td>
</tr>
<tr>
    <td><CopyableCode code="enter_muted" /></td>
    <td><code>boolean</code></td>
    <td>Whether participants enter conference room muted (wire: enterMuted)</td>
</tr>
<tr>
    <td><CopyableCode code="events_channel" /></td>
    <td><code>string</code></td>
    <td>The events channel hash (wire: eventsChannel)</td>
</tr>
<tr>
    <td><CopyableCode code="language" /></td>
    <td><code>string</code></td>
    <td>The conference sounds language (de, en, es, fr, it)</td>
</tr>
<tr>
    <td><CopyableCode code="pin" /></td>
    <td><code>string (password)</code></td>
    <td>The conference pin number</td>
</tr>
<tr>
    <td><CopyableCode code="record_status" /></td>
    <td><code>boolean</code></td>
    <td>Whether conference is recorded (wire: recordStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="report_ai_content" /></td>
    <td><code>string</code></td>
    <td>AI generated content (summary and/or transcript) appended to the conference report mail. Requires recordStatus and a reportStatus other than none; set it back to none before disabling them (none, summary, transcript, transcript+summary) (wire: reportAiContent)</td>
</tr>
<tr>
    <td><CopyableCode code="report_email" /></td>
    <td><code>string</code></td>
    <td>The email address to send conference report to (wire: reportEmail)</td>
</tr>
<tr>
    <td><CopyableCode code="report_status" /></td>
    <td><code>string</code></td>
    <td>The status of the reporting (customer, none, other) (wire: reportStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="room_number" /></td>
    <td><code>integer</code></td>
    <td>The conference room number (wire: roomNumber)</td>
</tr>
<tr>
    <td><CopyableCode code="white_label_report" /></td>
    <td><code>boolean</code></td>
    <td>True if you want to receive a white-labelled mail report of your conference (wire: whiteLabelReport)</td>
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
    <td>Get the conference settings. Returns the conference settings: PIN, language, announcements and other options.</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Update the conference settings. Updates the PIN, language, muted entry, recording, anonymous rejection, announcement and report settings of the conference.</td>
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
<tr id="parameter-billing_account">
    <td><CopyableCode code="billing_account" /></td>
    <td><code>string</code></td>
    <td>The name of your billingAccount (wire: billingAccount)</td>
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

Get the conference settings. Returns the conference settings: PIN, language, announcements and other options.

```sql
SELECT
announce_sound_id,
announce_file,
announce_filename,
anonymous_rejection,
enter_muted,
events_channel,
language,
pin,
record_status,
report_ai_content,
report_email,
report_status,
room_number,
white_label_report
FROM ovh.telephony.conference_settings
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

Update the conference settings. Updates the PIN, language, muted entry, recording, anonymous rejection, announcement and report settings of the conference.

```sql
REPLACE ovh.telephony.conference_settings
SET 
announce_file = {{ announce_file }},
announce_sound_id = {{ announce_sound_id }},
anonymous_rejection = {{ anonymous_rejection }},
enter_muted = {{ enter_muted }},
language = '{{ language }}',
pin = '{{ pin }}',
record_status = {{ record_status }},
report_ai_content = '{{ report_ai_content }}',
report_email = '{{ report_email }}',
report_status = '{{ report_status }}',
white_label_report = {{ white_label_report }}
WHERE 
billing_account = '{{ billing_account }}' --required
AND service_name = '{{ service_name }}' --required;
```
</TabItem>
</Tabs>
